## 一、两种场景
- 一种是：每次构建完成打的镜像不包含`tag`，所以每一次再次发版的时候，就会将之前的镜像资源包给覆盖了，并且原来的`Tag`、`REPOSITORY`都为`none`。
- 另一种是：每一次都打包成的镜像都包含`tag`，并且这个`tag`也是有规律的，所以就需要过滤掉最近几次的`tag`，其余的全部删除。


## 二、场景一
这里以自由风格类型的配置为例：
只需要在`Build Steps`中的脚本改为：
```shell
npm install
npm run build

echo "================ 开始远程部署 ================"

# 1. 将打包产物传到目标服务器的对应目录下
# 注意：如果你的打包产物不叫 dist，请改成 build 或你的实际目录
scp -r -o StrictHostKeyChecking=no dist Dockerfile nginx.conf deploy@101.200.232.72:/opt/intelligent-web/

# 2. 远程执行 Docker 构建和启动命令
ssh -o StrictHostKeyChecking=no deploy@101.200.232.72 << 'EOF'
  echo "当前登录用户: $(whoami)"
  cd /opt/intelligent-web || exit 1

  echo "================ 开始构建 Docker 镜像 ================"
  # 构建镜像（注意最后有个点 . ）
  docker build -t intelligent-web:v1 .

  echo "================ 启动 Docker 容器 ================"
  # 先停止并删除旧的容器（|| true 防止首次部署因找不到容器而报错导致流水线中断）
  docker stop intelligent-web-container || true
  docker rm intelligent-web-container || true

  # 运行新容器，映射到宿主机的 8080 端口
  docker run -d --name intelligent-web-container -p 8085:80 intelligent-web:v1
  
  echo "================ 清理悬空镜像 ================"
  docker image prune -f   # 👈 新增：放在新容器启动之后

  echo "================ 部署完成，当前运行容器如下 ================"
  docker ps | grep intelligent-web-container
EOF

echo "================ 远程部署执行结束 ================"
```
这里`docker image prune -f` 就是删除所有的空镜像。

## 三、场景二
这里以流水线配置为例：
```shell
    stage('Cleanup') {
        steps {
            sshagent(credentials: ['deploy']) {
                    sh '''
                    ssh ${DEPLOY_HOST} << 'EOF'
                    IMAGE_NAME="intelligent-web-prod"
                    KEEP_COUNT=3
                    ALL_TAGS=$(docker images --format '{{.Tag}}' "${IMAGE_NAME}" | grep -E '^[0-9]+$' | sort -n)
                    TOTAL=$(echo "${ALL_TAGS}" | grep -c . || true)
                    if [ "${TOTAL}" -gt "${KEEP_COUNT}" ]; then
                        DELETE_COUNT=$((TOTAL - KEEP_COUNT))
                        echo "${ALL_TAGS}" | head -n "${DELETE_COUNT}" | while read -r tag; do
                        echo "删除旧镜像: ${IMAGE_NAME}:${tag}"
                        docker rmi "${IMAGE_NAME}:${tag}" || true
                    done
                    else
                        echo "当前数字Tag数量为 ${TOTAL}，未超过 ${KEEP_COUNT}，无需清理。"
                    fi
                EOF
                    '''
                }
            }
        }
```
这里新增一个`stage`主要用作清理`镜像`，目前只保留四个镜像，当前`latest`镜像以及前三个版本的镜像。
