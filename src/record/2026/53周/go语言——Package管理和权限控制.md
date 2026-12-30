## 一、案例
在`golang`中可以将逻辑相似的功能抽离到一个`package`中，比如存在一个项目`awesomeProject`，现在想要将计算方法抽离出一个`package`，
此时可以新建一个文件夹`jisuan`，在这个文件夹下新建一个文件`max.go`文件。代码如下：
```go
package jisuan

func Max(a int, b int) int {
	if a > b {
		return a
	}
	return b
}
```

在`main.go`文件引入：
```go
package main

import "awesomeProject/jisuan"

func main() {
	maxValue := jisuan.Max(10, 20)
	println(maxValue)
}
```
这里注意在`package`引入时，需要从项目路径开始。

## 二、注意点
**1、Package中小写方法：**
如果是首字母小写的方法名，则只能在当前`package`中使用。
`awesomeProject/jisuan/max.go`
```go
func min(a, b int) int {
	if a < b {
		return a
	}
	return b
}
```
`awesomeProject/jisuan/setting.go`
```go
package jisuan

func main() {
	minValue := min(10, 20)
	println(minValue)
}
```
