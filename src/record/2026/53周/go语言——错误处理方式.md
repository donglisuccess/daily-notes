## 一、案例
**案例一:**
```go
package main

import "strconv"

func main() {
	var n = "123"

	i, err := strconv.Atoi(n)
	println("i:", i)
	println("err:", err == nil)
}
// 输出
// i: 123
// err: true
```
**案例二：**
```go
package main

import "strconv"

func main() {
	var n = "12xx"

	i, err := strconv.Atoi(n)
	println("i:", i)
	println("err:", err == nil)
}

// 输出
// i: 0
// err: false
```
这里`strconv.Atoi`方法是将传入的字符串转化为数字，并且返回两个值，一个是后的值，一个是`error`。

## 二、开发中如何使用报错
```go
package main

import "errors"

func divide(a float64, b float64) (float64, error) {
	if b == 0 {
		return 0, errors.New("divide by zero")
	} else {
		return a / b, nil
	}
}

func main() {
	i, err := divide(10, 0)
	println(i, err.Error())
}
// 输出
// 0 divide by zero
```