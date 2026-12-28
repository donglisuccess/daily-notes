## 一、场景分析
```go
package main

import "time"

func add(a *int) {
	*a++
}

func main() {
	var i = 0
	var t int = 0
	for t < 1000 {
		go add(&i)
		t++
	}
	time.Sleep(2 * time.Second)
	println(i)
}
```
这里开启了`1000`个协程，同时去操作同一个数据，此时会发现最终打印出`i`的值，很多时候都是小于`1000`。

## 二、原因分析
主要原因是：比如说一个协程，去内存中读取`＆i`的值，然后进行`+1`操作后，再放入内存中，但是与此同时，另一个协程从也从内存中读取`&i`的值，然后进行`+1`操作后，此时会对上次同时取出没有放回的数值进行覆盖，所以就会导致进行`1000`次累加，但是结果不为`1000`。

## 三、解决方案
这里的原因是：高并发导致的问题，所以可以使用互斥锁解决。
```go
package main

import (
	"sync"
	"time"
)

var m = sync.Mutex{}

func add(a *int) {
	m.Lock()
	*a++
    m.Unlock()
}

func main() {
	var i = 0
	var t int = 0
	for t < 1000 {
		go add(&i)
		t++
	}
	time.Sleep(2 * time.Second)
	println(i)
}
```
这里使用`m.Lock()`进行加锁，当执行（*a++）完成后，再使用`m.Unlock()`将锁放开。

## 四、补充
这里还存在一个问题，在函数代码中存在很多代码逻辑时，并不知道哪里会不会报错，如果要是报错`m.Unlock`没有执行，此时就会出现死锁的情况。
这时可以使用`defer`后加上死锁。
```go
func add(a *int) {
	m.Lock()
    defer m.Unlock()
	*a++
}
```
