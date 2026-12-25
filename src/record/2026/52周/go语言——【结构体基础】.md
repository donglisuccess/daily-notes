## 一、结构体定义
在`golang`中是不存在`class`类的，但是会存在类似功能的东西——结构体。
结构体定义使用的关键字是：`struct`。
如下代码所示结构体的定义：
```go
func main() {
	var user struct {
		name    string
		age     int
		address string
	}
	println(user.name)
}
```
上面代码无法进行复用，如果需要进行复用，则需要使用`type`进行定义。
```go
func main() {
	type userType struct {
		name    string
		age     int
		address string
	}
	user1 := userType{}
	println(user1.name)
}
```

## 二、结构体付初始值
**方式一：**
```go
package main

func main() {
	type userType struct {
		name    string
		age     int
		address string
	}

	var u1 = userType{
		name:    "jack",
		age:     23,
		address: "天津市西青区",
	}
	println(u1.name)
	println(u1.age)
	println(u1.address)
}
```
**方式二：**
```go
package main

func main() {
	type userType struct {
		name    string
		age     int
		address string
	}

	var u1 userType = userType{"jack", 20, "天津市西青区"}
	println(u1.name)
	println(u1.age)
	println(u1.address)
}
```

## 三、结构体值访问
结构体值访问是通过`.key`的形式访问
```go
package main

func main() {
	type userType struct {
		name    string
		age     int
		address string
	}

	var u1 userType = userType{"jack", 20, "天津市西青区"}
	println(u1.name)
	println(u1.age)
	println(u1.address)
}
```

## 四、结构体指针访问值
在`golang`中可以通过指针进行值访问。也可以理解为一种语法糖。代码如下：
```go
package main

func main() {
	type userType struct {
		name    string
		age     int
		address string
	}
	var u1 userType = userType{
		name:    "zhangsan",
		age:     20,
		address: "美国加利福尼亚州大王庄",
	}
	println(u1.address)
	println((&u1).address)
}
```
上述代码中`u1.address`和`(&u1).address`的结果都是一样的，但是注意这里的`()`不能省略。
## 五、结构体继承(组合)
```go
package main

func main() {
	type userType struct {
		name    string
		age     int
		address string
	}
	type studentType struct {
		userType
		studentCode int
		score       int
	}
	var stu1 studentType = studentType{
		name:        "张三",
		age:         20,
		address:     "美国家乐福尼亚",
		studentCode: 1,
		score:       100,
	}
	println(stu1.name)
	println(stu1.age)
	println(stu1.address)
	println(stu1.studentCode)
	println(stu1.score)
}
```
如上述所示，如果一个类需要继承另一个类，则可以按照上述代码编写。