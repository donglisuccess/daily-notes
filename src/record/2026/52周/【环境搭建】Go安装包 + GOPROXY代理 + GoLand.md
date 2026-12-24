## 一、安装go语言安装包
地址：`https://golang.google.cn/dl/`，针对于不同系统去下载安装包。

## 二、查看版本
```shell
go version
```

## 三、配置go语言代理
主要目的是：在下载`go`语言相关依赖包时，走代理加快下载速度。
```shell
go env -w GOPROXY=https://goproxy.cn,direct
```
查看代理：
```shell
go env GOPROXY
```

## 四、安装goland编辑器
下载地址为：`https://www.jetbrains.com.cn/go/download/`

