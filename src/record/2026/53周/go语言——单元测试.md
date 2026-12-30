## 一、基础用法
**文件名：**以`_test.go`结尾。
**方法名：**以`TextXxxx`开头。
**参数为：**`t *testing.T`。
```go
package main

import "testing"

func TestMin(t *testing.T) {

}
```
![alt text](./images/go-test.png)

## 二、查看测试覆盖率
代码：
```go
package main

import "testing"

func TestMin(t *testing.T) {
	if got := min(1, 2); got != 1 {
		t.Errorf("min(1, 2) = %d; want 1", got)
	}
	if got := min(2, 1); got != 1 {
		t.Errorf("min(2, 1) = %d; want 1", got)
	}
	if got := min(1, 1); got != 1 {
		t.Errorf("min(1, 1) = %d; want 1", got)
	}
}
```
![alt text](./images/go-test-coverage.png)

## 三、官方规范写法
```go
package mathutil

import "testing"

func TestMin(t *testing.T) {
    tests := []struct {
        name string
        a, b int
        want int
    }{
        {"a < b", 1, 2, 1},
        {"a > b", 2, 1, 1},
        {"a == b", 1, 1, 1},
        {"negative", -5, -3, -5},
        {"zero", 0, 1, 0},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := Min(tt.a, tt.b)
            if got != tt.want {
                t.Errorf("Min(%d, %d) = %d; want %d", tt.a, tt.b, got, tt.want)
            }
        })
    }
}
```