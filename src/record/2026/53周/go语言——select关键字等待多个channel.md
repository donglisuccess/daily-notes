## 一、案例
```go
package main

import "time"

func main() {
	var c1 = make(chan string)
	var c2 = make(chan string)

	go func() {
		time.Sleep(5 * time.Second)
		c1 <- "hello world, 5 second！"
	}()

	go func() {
		time.Sleep(2 * time.Second)
		c2 <- "hello world, 2 second！"
	}()

	select {
	case msg := <-c1:
		println(msg)
	case msg := <-c2:
		println(msg)
	default:
		println("default")
	}
}
```