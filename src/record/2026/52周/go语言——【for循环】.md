## 一、三段式
```go
func main() {
	for i := 0; i < 10; i++ {
		println(i)
	}
}
```
**简写:**
```go
func main() {
	i := 0
	for i < 10 {
		println(i)
		i++
	}
}
```

## 二、for...range...
```go
var names = [3]string{"jack", "make", "fred"}
for _, name := range names {
	println(name)
}
```