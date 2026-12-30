## 一、创建文件夹
**os.Mkdir方法**
```go
package main

import "os"

func main() {
	// 1、创建文件夹
	_ = os.Mkdir("tmp", 0777)
}
```
这里调用返回`error`,可以不接受使用`_`, `0777`表示当前文件夹权限。
**注意：** 这里只能创建一个文件夹，并且在当前目录下创建。

**os.MkdirAll**
```go
package main

import "os"

func main() {
	// 1、创建文件夹
	_ = os.MkdirAll("tmp/dl/test", 0777)
}
```
这里调用返回`error`,可以不接受使用`_`, `0777`表示当前文件夹权限。
**注意：** 这里可以创建多个文件夹。

## 二、删除文件夹
**os.Remove**
```go
package main

import "os"

func main() {
    _ = os.Remove("tmp")
}
```
**注意：** 这里删除也只是删除一个文件夹。

**os.RemoveAll**
```go
package main

import "os"

func main() {
    _ = os.RemoveAll("temp")
}
```
**注意：** 这里删除可以删除其下面的全部文件夹/文件

## 三、创建文件
**os.Create**
```go
package main

import "os"

func main() {
	file, err := os.Create("dl.txt")
	println("创建文件名称:", file.Name())
	println(err)
}
```
这里的第一个参数：`file`其实就是一个文件结构体，其中包含文件的方法和属性。

## 四、打开文件
```go
package main

import (
	"fmt"
	"io"
	"log"
	"os"
)

func main() {
	file, err := os.Open("dl.txt")
	if err != nil {
		log.Fatal(err)
	}
	defer file.Close()

	buf := make([]byte, 1024) // 一次读 1KB，不是 1 字节
	for {
		n, err := file.Read(buf)
		if n > 0 {
			fmt.Print(string(buf[:n])) // 只打印实际读到的 n 个字节
		}
		if err == io.EOF {
			break
		}
		if err != nil {
			log.Fatal(err)
		}
	}
}
```
**注意：** 打开文件，需要在`defer`后关闭文件。

## 五、读取文件
```go
func main() {
    bytes, err := os.ReadFile("dl.txt")
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println(string(bytes))
}
```
