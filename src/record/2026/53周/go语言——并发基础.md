## 一、案例
试想下，如果存在几个耗时的任务，这些任务之间相互没有任何影响，如果都再主进程中运行，此时主进程会非常满。
如下所示：
```go
package main

import (
	"fmt"
	"time"
)

func waitFiveSecond() {
	println("waitFiveSecond start")
	time.Sleep(5 * time.Second)
	println("waitFiveSecond end")
}

func waitTenSecond() {
	println("waitTenSecond start")
	time.Sleep(10 * time.Second)
	println("waitTenSecond end")
}

func main() {
	println("main start")
	waitFiveSecond()
	waitTenSecond()
	println("main end")
}
```
整个主进程执行完毕需要大约`15s+`的时长。

## 二、采用并发处理
```go
func main() {
	println("main start")
	go waitFiveSecond()
	go waitTenSecond()
	println("main end")
}
```
在每一个执行方法前需要增加`go`关键字。每次遇到这个都会再开一个协程去运行这个方法中的内容。
**但是现在出现一个问题**：
`waitFiveSecond`和`waitTenSecond`两个方法都在主进程中调用，主进程执行完毕后，就会退出，所以此时就无法输出`waitTenSecond end`和`waitFiveSecond end`，此时需要主进程不退出，加上`fmt.Scanln()`