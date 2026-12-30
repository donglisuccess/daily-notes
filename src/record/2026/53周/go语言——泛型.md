## 一、案例展示
```go
package main

func min(a int, b int) int {
	if a > b {
		return b
	}
	return a
}

func main() {
	minValue := min(10.1, 20.1)
	println("minValue:", minValue)
}
```
上述会报错：
```shell
# command-line-arguments
.\8、golang泛型.go:11:18: cannot use 10.1 (untyped float constant) as int value in argument to min (truncated)
.\8、golang泛型.go:11:24: cannot use 20.1 (untyped float constant) as int value in argument to min (truncated)
```
这个报错的原因是：在`min`方法对于参数的定义为`int`类型，但是传入的是`float`类型与函数要求的类型不一致。

## 二、解决方案
采用泛型，如下所示：
```go
func min[numType int | float64 | uint](a numType, b numType) numType {
	if a > b {
		return b
	}
	return a
}
```

## 三、将泛型抽离出来
```go
type numType interface {
	int | float64 | uint
}

func min[T numType](a T, b T) T {
	if a > b {
		return b
	}
	return a
}
```

## 四、go语言提前定义好的泛型
```go
import "cmp"

func min[T cmp.Ordered](a T, b T) T {
	if a > b {
		return b
	}
	return a
}
```
`cmp.Ordered`的源码实现：
```go
type Ordered interface {
	~int | ~int8 | ~int16 | ~int32 | ~int64 |
		~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 | ~uintptr |
		~float32 | ~float64 |
		~string
}
```