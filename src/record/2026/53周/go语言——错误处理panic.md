## 一、使用panic的原因
`panic` vs `error`：`error`是可预期业务错误要处理，panic是不可预期严重错误采用——数组越界、空指针、初始化失败。
例如：
```go
package main

func divideBy(a float64, b float64) (float64, error) {
	if b == 0 {
		panic("divide by zero")
	} else {
		return a / b, nil
	}
}

func main() {
	i, err := divideBy(10, 0)
	println(i, err)
}
```

## 二、recover方法
`recover`方法的作用是：`defer`函数捕获`panic`，阻止崩溃恢复流程。
例如：
```go
package main

func divideBy(a float64, b float64) (float64, error) {
	if b == 0 {
		panic("divide by zero")
	} else {
		return a / b, nil
	}
}

func divideByZero(a float64) (float64, error) {
	return divideBy(a, 0)
}

func main() {
	i, err := divideByZero(10)
	println(i, err)
}
```
但是这样可以在`devideByZero`中阻断程序崩溃，但是如何拿到错误信息呢？

## 三、panic抛出后如何拿到错误信息
```go
package main

import "fmt"

func divideBy(a float64, b float64) (float64, error) {
	if b == 0 {
		panic("divide by zero")
	} else {
		return a / b, nil
	}
}

func divideByZero(a float64) (float64, error) {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("panic:", r)
		}
	}()
	return divideBy(a, 0)
}

func main() {
	divideByZero(10)
}
```
