## 一、环境准备
现在存在四个服务：
- `git`代码仓库服务：提供代码库，用户开发代码、`jenkins`构建代码都从中获取。
- `jenkins`服务：提供`CI/CD`的部署流程。
- 部署服务器：承接上游`jenkins`打包后的产物，放到该服务器上，并进行容器化部署。
- 本地开发环境：开发程序。
接下来针对于不同服务进行详细介绍。

## 二、git代码服务
**1、创建一个git用户**
```shell
# -m 自动创建用户的家目录 -s 指定登录 Shell 为 bash
sudo useradd -m -s /bin/bash git

# 初始化密码
sudo passwd git
```

**2、安装git**
```shell
sudo yum install -y git
```

**3、在git用户下创建一个代码仓库**
```shell
cd /home/git

mkdir -p respo/intelligent-web.git

cd ./respo/intelligent-web.git

git init --bare
```

## 三、jenkins服务
### 1、初始化服务环境
**(1)、安装git & Git Plugin**
```shell
sudo yum install -y git 
```
`Git Plugin` 插件的主要作用是：`从git服务器上拉取代码`
![alt text](./images/jenkins-install-git-plugin.png)
安装完成`git plugins`插件后，就可以在项目中看到如上内容，此时就可以配置代码仓库：
```shell
git@ip:/home/git/respo/intelligent-web.git
```
`Credentials`表示从`jenkins`服务器向`git`代码服务器拉取代码时的身份认证。
这时候就需要通过`ssh-keygen -t rsa`创建公钥和私钥，此时需要将公钥放到`git`代码服务器的`.ssh/authorized_keys`中。
并且也需要将私钥放到如下：
![alt text](./images/jenkins-install-git-plugin-add-private-key.png)
![alt text](./images/jenkins-install-git-plugin-add-private-key-2.png)
这样配置完成后，就可以将无密码登录拉取`git`服务器上的代码了。

### 2、配置node & npm
这里以打包前端项目为例，就需要在`Jenkins`服务器中，新增插件`NodeJS Plugin`，这个插件主要作用是：提供 Node 和 npm 构建环境。

![alt text](./images/jenkins-install-node-plugin.png)
然后这里就可以显示我们配置的`node`
![alt text](./images/jenkins-install-node-plugin-2.png)

### 3、执行脚本
在`Build Steps` 中新增如下脚本：
```shell
npm install
npm run build

echo "================ 开始远程部署 ================"

# 1. 将打包产物传到目标服务器的对应目录下
# 注意：如果你的打包产物不叫 dist，请改成 build 或你的实际目录
scp -r -o StrictHostKeyChecking=no dist Dockerfile nginx.conf deploy@ip:/opt/intelligent-web/

# 2. 远程执行 Docker 构建和启动命令
ssh -o StrictHostKeyChecking=no deploy@ip << 'EOF'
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

  echo "================ 部署完成，当前运行容器如下 ================"
  docker ps | grep intelligent-web-container
EOF

echo "================ 远程部署执行结束 ================"
```

### 4、Credentials Plugin
这个插件的主要作用是：安全存储 `Git` 和 `SSH` 凭证。上面的用到的`私钥`都是通过这个插件进行存储的。

### 5、将代码发布的部署服务器中
安装插件：`SSH Agent Plugin`这个插件的主要作用是：在构建步骤中注入 SSH 私钥，便于远程部署。  

## 四、部署服务器
部署服务器主要作用就是用于将`jenkins`服务打包后的产物部署到服务器上。
**1、创建一个部署用户**
```
sudo useradd -m -s /bin/bash deploy

# 初始化密码
sudo passwd deploy
``` 

**2、给deploy用户分配到docker权限**
```shell
usermod -aG docker deploy
```

**3、确保部署服务存在nginx & docker**
```shell
# 确保存在nginx
nginx -v

# 确保存在docker
docker ps
```

这样整个一个完整的前端部署流程就完成了。