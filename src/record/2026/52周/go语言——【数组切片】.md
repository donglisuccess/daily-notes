## 一、基础语法
**初始化一个空切片**
```go
var arr3 []int
```
**将数组中元素切割**
```go
var arr [5]int = {1, 3, 5, 7, 9}
var arr2 = arr[1: 3]
println(arr2[0], arr2[1])
```

## 二、省略前后
```go
arr := [5]int{1, 2, 3, 4, 5}
arr2 := arr[:3]
arr3 := arr[2:]
println(arr2[len(arr2)-1])
println(arr3[len(arr3)-1])
```

## 三、数组完整切片
```go
arr4 := arr[:]

println(arr4[len(arr4)-1], len(arr4))
```

## 四、for range
```go
arr := [5]int{1, 2, 3, 4, 5}
arr4 := arr[:]

for _, value := range arr4 {
	println(value)
}
```

## 五、append扩容
```go
arr := [5]int{1, 2, 3, 4, 5}

arr4 := arr[:]

arr5 := append(arr4, 10, 9, 8)
for _, value := range arr5 {
	println(value)
}
```

