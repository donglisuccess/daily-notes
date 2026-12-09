## 一、配置可注册功能
`jenkins` ➡`系统管理`➡`全局安全配置`菜单下：

![alt text](./images/jenkins-allow-user-sign-in.png)

## 二、by 用户区分权限
如果需要按照`by 用户区分权限`需要安装一个插件：`Matrix Authorization`，安装完成后`重启jenkins服务`。

此时可有在`jenkins`➡`系统管理`➡`全局安全配置`

![alt text](./images/jenkins-user-manage.png)
可有给已注册的用户单独添加权限。

## 三、by 角色区分权限
如果需要按照`by 角色区分权限` 需要安装一个插件：`Role-based Authorization Strategy`，安装完成后`重启jenkins服务`。

此时可以在`jenkins`➡`系统管理`➡`Role Management`➡`分配角色`

![alt text](./images/jenkins-fenpei-role.png)

可以在里面针对于已存在用户给其分配到对应的角色，并且给角色分配对应权限。

## 四、workspace目录
每一个`job`都会存在一个`workspace目录`，这个目录主要作用是**是任务执行的工作目录，不是 Jenkins 本身的安装目录，也不是 GitHub 仓库。**
地址在：
```shell
/var/lib/jenkins/workspace/
```