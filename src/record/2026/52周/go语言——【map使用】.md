## 一、两种定义
**使用make方法定义**
```go
map1 := make(map[int]string)
map1[12] = "golang"
map1[15] = "java"
map1[18] = "python"
for key, value := range map1 {
	fmt.Printf("key: %v, value: %v\n", key, value)
}
```
**初始化值**
```go
map1 := map[int]string{
	10: "golang",
	15: "java",
	20: "python",
}
for key, value := range map1 {
	fmt.Printf("key:%d, value:%s\n", key, value)
}
```

## 二、查询
```go
map1 := map[int]string{
	10: "golang",
	15: "java",
	20: "python",
}
println(map1[10])
println(map1[15])
println(map1[20])
```

## 三、delete方法
```go
map1 := map[int]string{
	10: "golang",
	15: "java",
	20: "python",
}

// 删除map1中的key为10的值
delete(map1, 10)
```

## 四、len查看长度
```go
map1 := map[int]string{
	10: "golang",
	15: "java",
	20: "python",
}
println(len(map1))  // 3
delete(map1, 10)
println(len(map1))  // 2
```

## 五、ok变量
```go
map1 := map[int]string{
	10: "golang",
	15: "java",
	20: "python",
}
println(map1[10])
delete(map1, 10)
v, ok := map1[10]
println(v, ok)
```
如果值被删除了，然后再获取并不会报错，而是输出空字符串，获取值是还会返回这个值是否存在。

## 六、sync.map
在`go`语言中`map`是不支持并发的，而`sync.map`是支持并发情况的。