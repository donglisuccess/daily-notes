## 一、指针
指针的主要作用是指向一个变量值对应的内存地址。通过`&变量名`获取，类型为`*int`
```go
package main
func main() {
	var i int = 10
	var p *int = &i

	println(i)   // 10
	println(p)   // 0x1173ae23bea0
}
```

## 二、指针的指针
如上述所示代码指针也是一个数值，所以也存在一个指针可以指向这个值，获取可以通过`&p`，类型为`**int`
```go
func main() {
	var i int = 10
	var p *int = &i
	var pp **int = &p

	println(i)  // 10
	println(p)  // 0x2433b2f35e98
	println(pp) // 0x2433b2f35ea0
}
```

## 三、从地址值获取原值
上述是通过指针获取值的内存地址，也可以通过地址值来获取原值使用`*`来获取
```go
func main() {
	var i int = 10
	var p *int = &i
	var pp **int = &p

	println(i)
	println(p)
	println(pp)
	println(*pp)
	println(*p)

}
// 输出
// 10
// 0x2c55c9387e88
// 0x2c55c9387e98
// 0x2c55c9387e88
// 10
```
## 四、函数中传递指针改变全局变量
正常函数中值传递。
```go
import "fmt"

func add1(i int) int {
	i = i + 1
	return i
}
func main() {
	i := 1

	i2 := add1(i)
	fmt.Printf("i=%d, i2=%d\n", i, i2)
}
// 输出
// i=1, i2=2
```
改为指针传递
```go
package main

import "fmt"

func add1(p *int) int {
	*p = *p + 1
	return *p
}
func main() {
	i := 1
	i2 := add1(&i)
	fmt.Printf("i=%d, i2=%d\n", i, i2)
}

// 输出
// i=2, i2=2
```