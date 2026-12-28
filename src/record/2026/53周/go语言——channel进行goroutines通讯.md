## 一、channel基本定义
```go
var c = make(chan string)
```
## 二、channel无缓存和有缓存定义
```go
// 无缓存
var c = make(chan string)

// 有缓存
var c = make(chan string, 1)
```
这里的`make`方法的第二个参数表示缓存的大小。如果不传，则表示`0`。就是其中不会缓存任何数据。

## 三、channel写数据 & 取数据
```go
// 写入数据
var c = make(chan string, 10)
c <- "hello"

// 取数据
var s = <- c
println(s)
```
这里往里面写入和取出都使用`<-`符号。

## 四、无缓存会导致死锁
```go
var c = make(chan string)
c <- "hello"
<- c
```
这里会报错：
```shell
fatal error: all goroutines are asleep - deadlock!

goroutine 1 [chan send]:
main.main()
```
出现这个错误的原因是：由于在定义的时候，没有设置`channel`缓存，所以此时往里面写是写不进去的，并且读也读不出来，就是报死锁。

## 五、案例
```go
package main

func main() {
	var c = make(chan string)

	go func() {
		c <- "hello world"
	}()

	msg := <-c
	println("子协程数据通讯:", msg)
}
```
如上述代码所示：实现的功能是存在两个进程`主进程`、`go`后面的匿名函数是一个协程。在主进程中定义了一个无缓存的`channel`，在协程中往`channel`放入`hello world`，
由于其没有缓存，所以此时在这个协程运行中，就会卡在这里。在主进程中需要取`channel`取出值，此时这个协程才能继续往下继续执行，而主进程也会获取到信息。
