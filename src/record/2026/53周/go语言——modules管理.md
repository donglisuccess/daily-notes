## 一、案例
现在开发一个项目需要用到第三方的项目作为依赖。此时如何处理？
**1、先将项目拉取下来**
```shell
go get github.com/gin-gonic/gin
```

**2、在代码中导入并使用**
```go
package main

import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()
    r.GET("/ping", func(c *gin.Context) {
        c.JSON(200, gin.H{"message": "pong"})
    })
    r.Run(":8080")
}
```
这里的引入都是通过`import`引入，并且在后面加入`github.com/xxx`
![alt text](./images/go-modules.png)

## 二、如何发一个go语言包
**1、清理与最终验证**
```go
go mod tidy      # 清理不再需要的依赖
go test ./...    # 运行全部测试，确认一切正常
```

**2、提交代码变更**
```go
git add .
git commit -m "mymodule: changes for v0.1.0"
```

**3、创建版本标签**
```go
git tag v0.1.0
```

**4、推送标签到远程仓库**
```go
git push origin v0.1.0
```

**5、如何验证发布成功**
在另一个项目中
```go
go get github.com/yourname/repo@v0.1.0
```

## 三、modules和package的区别是啥？
你“发布一个 `Go` 包”时，实际发布的是一个 `module`；别人 `go get` 的也是 `module`；而 `package` 是 `module` 内部被 `import` 的具体代码包。