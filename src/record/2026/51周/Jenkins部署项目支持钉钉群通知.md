## 一、在钉钉群聊中创建机器人
在钉钉中创建一个群聊，在【群管理】中【添加机器人】。【安全设置】可以增加【ip地址】，可以填写【部署服务器】的ip地址。


## 二、在 Jenkins 中安装并全局配置插件
**1、安装插件**
进入 Jenkins 的 “Manage Jenkins” → “Manage Plugins” → “Available plugins”，搜索 DingTalk 并安装。安装后需要重启 Jenkins 生效。

**2、全局配置**
重启后，进入 “Manage Jenkins” → “Configure System”，找到 “钉钉配置” 区域。

**3、添加机器人**
点击“添加”，将第一步获取的 Webhook 地址和加签密钥填入对应位置即可。

![alt text](./images/jenkins-dingding.png)

**4、在自定义内容区域自定义发送的消息**
```shell
- 构建编号：${BUILD_NUMBER}
- 构建日志：${BUILD_URL}console
```
