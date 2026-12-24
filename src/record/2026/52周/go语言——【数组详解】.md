## 一、声明与初始化
```go
	var a [5]int            // 长度为5，元素全部补充为0
	var s [3]string         // 长度为3，元素全部补充为""
	b := [3]int{1, 3, 5}    // 字面量
	c := [...]int{1, 2, 3}  // 编译器推断长度，类型为[3]int
	d := [5]int{1, 2, 4}    // 其余元素都为0
	e := [5]int{0: 1, 3: 3} // 指定索引

	println(a[0])
	println(s[0])
	println(b[2])
	println(c[2])
	println(d[2])
	println(e[3])
```

## 二、访问与遍历
```go
array := [5]int{1, 2, 3, 4, 5}

for _, value := range array {
	println(value)
}
```

## 三、多维数组
```go
var maxtrix = [2][3]int{
	{1, 2, 3},
	{4, 5, 6},
}
println(maxtrix[0][1])
```