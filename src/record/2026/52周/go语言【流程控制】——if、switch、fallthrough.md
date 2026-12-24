## 一、if语句
```go
func main() {
	var num = 10
	if num > 100 {
		println("大于100")
	} else {
		println("小于100")
	}
}
```

## 二、switch & case & fallthrough
```go
func main() {
    var grade rune = 'A'
	switch grade {
	    case 'A':
		    fmt.Println("A")
		    fallthrough
	    case 'B':
		    fmt.Println("B")

	    default:
		    fmt.Println("unknown")
	    }
}
```
`fallthrough`如果要是匹配到`A`了，此时还会继续向下匹配到`B`。