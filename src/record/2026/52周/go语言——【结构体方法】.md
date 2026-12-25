## 一、如何给结构体增加方法
在`golang`中没有`class`类，但是有`struct`结构体，如果这个结构体存在一些操作该如何处理呢？在`class`中存在类上的方法，所以在`struct`中也存在方法。代码如下：
```go
package main

type userType struct {
	name    string
	age     int
	address string
}

func (userType2 userType) updateUserName(name string) {
	userType2.name = name
}

func main() {
	var u1 userType = userType{
		name: "dawei",
	}
	println(u1.name)
	u1.updateUserName("lisi")
	println(u1.name)
}
```
这里我们执行了`updateUserName`前后都打印了`u1`上面的`name`属性。但是此时会发现两个值都一样，所以会发现没有修改。原因在于**结构体在传递的时候，也是值传递**，所以`userType2`其实就是一个数据拷贝，所以为了解决这个问题，我们可以改为**传递指针**。
```go
package main

type userType struct {
	name    string
	age     int
	address string
}

func (userType2 userType) updateUserName(name string) {
	userType2.name = name
}

func main() {
	var u1 userType = userType{
		name: "dawei",
	}
	println(u1.name)
	u1.updateUserName("lisi")
	println(u1.name)
}
```
将方法改为：
```go
func (userType2 *userType) updateUserName(name string) {
	userType2.name = name
}
```
就可以了。

## 二、方法和函数的区别？
**相同点：**
- 方法和函数都是值传递。
- 关键字结构类似
**不同点：**
- 方法比函数多一个()，用于依附于某一个结构体中。也就是说方法离不开结构体，函数可以独立存在。
