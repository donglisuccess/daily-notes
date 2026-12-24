## 一、变量定义
**写法一:**
变量定义使用`var`进行定义
```go
package main

func main() {
	var num int = 10

	println(num)
}
```
其中`int`省略，可以根据后面的数据类型进行推导。

**写法二:**
```go
package main

func main() {
	num := 10

	println(num)
}
```
将`var`省略了，以及类型也省略了。
**写法三：多个变量一起定义**
```go
package main

func main() {
	var num, num2 = 1, 2

	println(num)
	println(num2)
}
```
## 二、常量定义
**基础使用:**
```go
const name string = "hello"
println(name)
```
**多个定义**
```go
const (
	A = "jenck"
	B = "hello"
	C = "world"
)
println(A, B, C)
```
**iota使用**
```go
const (
	A = iota
	B
	C
	D
)
println(A, B, C, D)

// 输出
0 1 2 3
```
可以将`iota`理解为一个计数器。

## 三、数据类型
**int类型**
在`int`类型中，可以分为`int`、`int8`、`int16`、`int32`、`int64`、`uint`、`uint8`、`uint16`、`uint32`、`uint32`
其中`intx`表示有符号的，比如`int8`表示8位，并且最前面一位是符号位，所以其取值范围是`-128~127`，`uintx`表示的是无符号位，比如`uint8`表示8位，没有符号位，此时可以表示的范围是：`0-255`。

**string类型**
```go
var str string = "hello"
println(str)
```

**bool类型**
```go
var isflag bool = true
println(isflag)
```

**rune类型**
```go
var c rune = 'C'
println(c)
fmt.Printf("%c\n", c)
```
`rune`类型表示`utf-8`字符，包含`ascll`编码。

## 四、函数定义
**基础使用**
```go
func add(x int, y int) int {
	return x + y
}

func main() {
    var a = add(1, 2)
	println(a)
}
```

**函数多返回值**
```go
func add(x int, y int) (int, int) {
	return y, x
}

func main() {
    var a, b = add(1, 2)
	println(a)
	println(b)
}
```

**函数作为返回值**
```go
func add(x int, y int) func(int, int) int {
	return func(x int, y int) int {
		return x + y
	}
}
```

