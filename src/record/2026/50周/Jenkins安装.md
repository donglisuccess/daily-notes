## 一、检查服务器配置
**1、查看操作系统**
```shell
cat /etc/os-release
```
**2、查看系统内核**
```shell
uname -a
```
**3、查看cpu**
```shell
lscpu | grep -E 'CPU\(s\)|Model name'
```
**4、查看内存**
```shell
free -h
```
**5、查看磁盘**
```shell
df -h
```
**6、查看java版本**
```shell
java -version
```

## 二、安装jenkins
**1、添加jenkins软件源**
```shell
wget -O /etc/yum.repos.d/jenkins.repo \
https://pkg.jenkins.io/rpm-stable/jenkins.repo
```
**2、导入 Jenkins GPG 签名密钥**
GPG 密钥用于验证软件包来源，避免安装未经信任的 RPM 包。
```shell
rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key
```
**3、安装 Jenkins**
```shell
dnf makecache

dnf install -y jenkins
```
**4、查看安装版本**
```shell
jenkins --version
```

## 三、启动 jenkins
**1、开机自启**
```shell
systemctl enable jenkins
```
**2、检查状态**
```shell
systemctl status jenkins
```
**3、启动服务**
```shell
systemctl start jenkins
```
**4、重启服务**
```shell
systemctl restart jenkins
```

启动成功后，你可以通过浏览器访问`http:ip:8080`可以看到如下界面。
![alt text](./images/jenkins-install.png)