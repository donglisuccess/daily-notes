## 一、示例
比如说，现在存在两个结构体，都存在`address`属性，并且这两个结构体都需要修改`address`的方法。此时如下所示：
```go
type userType struct {
	name    string
	age     int
	address string
}

type enterpriseType struct {
	compName string
	address  string
}

func (u *userType) changeAddress(address string) {
	u.address = address
}

func (c *enterpriseType) changeAddress(address string) {
	c.address = address
}
```
这时候就会出现一个问题：两者都存在`changeAddress`方法，是否可以将其合并到一起呢？
```go
type addresses interface {
    changeAddress(str string) 
} 

func updateAddress(a addresses, address) {
    a.changeAddress(address)
}
```
这样其实就需要用到接口
```go
package main

type addresses interface {
	changeAddress(string2 string)
}

type userType struct {
	name    string
	age     int
	address string
}

type enterpriseType struct {
	compName string
	address  string
}

func (u *userType) changeAddress(address string) {
	u.address = address
}
func (c *enterpriseType) changeAddress(address string) {
	c.address = address
}

func updateAddress(a addresses, address string) {
	a.changeAddress(address)
}

func main() {
	u1 := userType{
		name:    "张三",
		age:     20,
		address: "安徽省",
	}
	println(u1.address)
	updateAddress(&u1, "天津市")
	println(u1.address)

	c1 := enterpriseType{
		compName: "众安科技公司",
		address:  "上海市",
	}
	println(c1.address)
	updateAddress(&c1, "深圳市")
	println(c1.address)
}
```
注意：`golang`是隐式接口，无需`implements`，实现所有的方法自动满足。

## 二、好处
相比于`java`等语言来说，`go`语言的隐式接口，耦合度低，灵活性高。