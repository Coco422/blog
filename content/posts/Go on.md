---
title: Go Learn 变成 Go on 了
description: 接着上次的 Go 基础语法，用镜像站查文件大小的例子读懂方法、接口、错误处理和并发，再用测试找出一行会把空文件判成 404 的改动。
date: 2026-12-14T16:30:50+08:00
license: Licensed under CC BY-NC-SA 4.0
hidden: false
comments: true
draft: false
lastmod: 2026-12-14T16:47:15+08:00
showLastMod: true
tags:
  - go
categories:
  - go-learn
---

翻了下去年写的[《go 怎么学》]({{< relref "posts/go 怎么学.md" >}})，起因是想搞个镜像站。原本说第 28 天，手里应该有一套多租户用户系统。

睡一觉醒来发现世界已经大变样。大睡理论正在发力。

AI 发展得太快了，我已经两年多没手写代码了。思来想去，算了，不如学到能看懂代码就停一停吧。

[Day01]({{< relref "posts/Day01 Go 环境与基础.md" >}}) 记过函数和多返回值，[上次]({{< relref "posts/Go 基础语法（2026-10-17）.md" >}}) 写到 map 和闭包，我去看了一圈，接着这俩继续吧。

## 这次怎么学

假设有个查文件大小的接口，库里有个空文件叫 `empty.zip`，还有个 42 字节的 `go.zip`。**查空文件应该成功，查不到文件才回 404。**

给自己留八次练习，一次看一小段，差不多 15 到 25 分钟。

| 次数 | 看哪里 | 合上笔记能答出来就过 |
| --- | --- | --- |
| 1 | `main.go` | 为什么查两次只记一次命中？ |
| 2 | `lookup.go` | 同一个 `s.Size` 怎么会跑到两处不同的代码？ |
| 3 | `lookup_test.go` | 错误前面加了文件名，怎么还能认出来？ |
| 4 | `handler.go` | 请求里的文件名怎么变成 JSON 里的数字？ |
| 5 | `handler_test.go` | 没起服务，怎么知道会不会回 404？ |
| 6 | `stream.go` | 发送方卡住了，谁能让它退出？ |
| 7 | `stream_test.go` | 读到 0 怎么知道还有没有下一个值？ |
| 8 | 看一行 diff | 能不能给 AI 一个能复现问题的输入？ |

## 1. 方法

`main.go` 里还是用上次那个 map，key 放文件名，value 放文件大小。外面套了个结构体，多记一下查到了几次。

```go
package main

import "fmt"

type Mirror struct {
	Files map[string]int64
	Hits  int
}

func (m *Mirror) Size(name string) (int64, bool) {
	n, ok := m.Files[name]
	if ok {
		m.Hits++
	}
	return n, ok
}

func main() {
	m := Mirror{Files: map[string]int64{"empty.zip": 0, "go.zip": 42}}
	fmt.Println(m.Size("empty.zip"))
	fmt.Println(m.Size("missing.zip"))
	fmt.Println(m.Hits)
}
```

`func (m *Mirror) Size(name string) (int64, bool)`

我先把 `(m *Mirror)` 遮住，剩下的就跟 Day01 里写的函数一样了。传个文件名进去，返回文件大小和一个 bool。

`(m *Mirror)` 这部分叫接收者。这里的 m 我暂时按 Java 里的 `this` 理解。方法里用 `m.Files`，指的就是调这个方法的那个 Mirror 里的 Files。

两个地方都叫 m 只是碰巧。把 main 里的 m 全改成 mirror，方法里用的还是 m。

<details>
<summary>go run main.go 的输出</summary>

```text
0 true
0 false
1
```

`empty.zip` 在 map 里存的大小就是 0，`missing.zip` 查不到，拿到的也是 0。上次记的 `n, ok := m.Files[name]` 正好用上，只有第一次的 ok 是 true，所以最后 `m.Hits` 是 1。

</details>

把 `(m *Mirror)` 改成 `(m Mirror)` 再跑，最后一行就变成 0 了。少了个星号，传进来的是一份副本，`m.Hits++` 加在副本上，main 里那个 m 的 Hits 还是初始值。

不过同样是这个副本，如果在方法里改 `m.Files["go.zip"] = 100`，回到 main 里再查，大小也会变成 100。复制结构体的时候，里面的 map 还是共用的。

## 2. 接口

`main.go` 用最开始那版。同一个目录再放个 `lookup.go`。

```go
package main

import (
	"errors"
	"fmt"
)

type Sizer interface {
	Size(string) (int64, bool)
}

type Index map[string]int64

func (idx Index) Size(name string) (int64, bool) {
	n, ok := idx[name]
	return n, ok
}

var ErrMissing = errors.New("file not found")

func lookup(s Sizer, name string) (int64, error) {
	n, ok := s.Size(name)
	if !ok {
		return 0, fmt.Errorf("%s: %w", name, ErrMissing)
	}
	return n, nil
}
```

以前写 Java 的话我会去找 `implements Sizer`，Go 里不用写这个。这里的接口只定义了一个方法 `Size(string) (int64, bool)`，方法名、参数类型和返回值类型都对得上就行。

除了前面那个 `*Mirror`，这里还有个 `Index` 也实现了这个接口。`type Index map[string]int64` 定义了个新类型，底下还是个 map，也可以给它写方法。

所以读到 `s.Size(name)` 这里，我得往回翻一下是谁调的 `lookup`。比如把这几行加到 main 里面，放在 m 声明之后。

```go
m.Size("go.zip")
lookup(&m, "go.zip")
lookup(Index(m.Files), "go.zip")
lookup(m, "go.zip")
```

传 `&m` 进去，文件查到了会给 `m.Hits` 加一。传 `Index(m.Files)` 进去，用的还是同一份数据，走的是 `Index.Size`，没计数。

最后一行过不了编译。

<details>
<summary>go run main.go lookup.go 报错</summary>

```text
Mirror does not implement Sizer (method Size has pointer receiver)
```

单独写 `m.Size("go.zip")` 可以，m 是个能取地址的变量，Go 会帮忙补成 `(&m).Size("go.zip")`。

传给接口的时候就没有这个待遇了。这里要看类型的[方法集](https://go.dev/ref/spec#Method_sets)，Size 写在 `*Mirror` 上，所以 `lookup` 得传 `&m`。

</details>

## 3. fmt.Errorf 里的 %w

前面临时加的四行先撤掉，不然后面 `go test` 也编译不过。

`Size` 返回的第二个值是 bool，到 `lookup` 这里换成了 error。查空文件返回 `0, nil`，查不到文件返回 0 和一个带文件名的错误。

这两个放在 `lookup_test.go` 里一起测。

```go
package main

import (
	"errors"
	"testing"
)

func TestLookup(t *testing.T) {
	idx := Index{"empty.zip": 0}
	n, err := lookup(idx, "empty.zip")
	if err != nil || n != 0 {
		t.Fatalf("empty: got %d, %v", n, err)
	}

	_, err = lookup(idx, "missing.zip")
	if !errors.Is(err, ErrMissing) {
		t.Fatalf("missing: got %v", err)
	}
}
```

测试文件名以 `_test.go` 结尾，函数名以 `Test` 开头。目录里跑 `go test -v *.go` 就能看到 `TestLookup`。

这里第二次调 lookup 写的是 `_, err =`。文件大小用不上了，直接丢给 `_`。err 在前面声明过，左边一个新变量都没有，所以这次不能用 `:=`。

<details>
<summary>把 %w 换成 %v 的测试结果</summary>

`lookup_test.go:17: missing: got missing.zip: file not found`

两种写法打印出来都是 `missing.zip: file not found`。测试里用的是 [errors.Is](https://pkg.go.dev/errors#Is)，它没去比这串字。

`fmt.Errorf("%s: %w", name, ErrMissing)` 会把原来的 `ErrMissing` 包在里面，`errors.Is` 还能找到它。换成 `%v` 就只剩下拼好的这串字了。

用 `%w` 包过一层以后，直接拿 `err == ErrMissing` 比较也是 false。

</details>

## 4. http.HandlerFunc

上次那个闭包的例子，调用 `adder()` 拿到一个函数，再调这个函数才开始做加法。

`handler.go` 里也有个 `return func`。调 `handler(idx)` 的时候把 idx 传进去，等请求进来，里面的函数还能拿它查文件。

```go
package main

import (
	"encoding/json"
	"errors"
	"log"
	"net/http"
)

func handler(s Sizer) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		name := r.URL.Query().Get("name")
		n, err := lookup(s, name)
		if errors.Is(err, ErrMissing) {
			http.Error(w, "not found", http.StatusNotFound)
			return
		}
		if err != nil {
			http.Error(w, "lookup failed", http.StatusInternalServerError)
			return
		}
		w.Header().Set("Content-Type", "application/json")
		if err := json.NewEncoder(w).Encode(map[string]int64{"size": n}); err != nil {
			log.Print(err)
		}
	}
}
```

拿 `/size?name=go.zip` 举例，`r.URL.Query().Get("name")` 取到的就是 `go.zip`。lookup 返回 `42, nil`，前面两个 if 都跳过去，最后往 w 里写了个 `{"size":42}`。

这里有两个 err。外面那个是查文件的结果，最后一行 `if err := ...` 又声明了一个，所以 `log.Print(err)` 打印的是写 JSON 时出的错。

<details>
<summary>少写一个 return 的情况</summary>

现在的 lookup 只会报找不到文件这一种错，正常走不到 500 那里。把 404 下面的 `return` 删掉，查 `missing.zip`，测试里拿到的结果是这样。

`missing.zip: got 404 "not found\nlookup failed\n"`

`http.Error` 写完响应，后面的代码还会继续跑。err 还是原来那个 err，所以下一个 if 也进去了。状态码早就写了 404，改不了，正文倒是写进去了两行。

</details>

## 5. httptest

`handler_test.go` 里把返回的内容也一起比了。上面少写 return 那个例子，单看状态码就测不出来。

```go
package main

import (
	"net/http/httptest"
	"testing"
)

func TestHandler(t *testing.T) {
	h := handler(Index{"empty.zip": 0, "go.zip": 42})
	cases := []struct {
		name string
		code int
		body string
	}{
		{"go.zip", 200, "{\"size\":42}\n"},
		{"empty.zip", 200, "{\"size\":0}\n"},
		{"missing.zip", 404, "not found\n"},
	}

	for _, tc := range cases {
		req := httptest.NewRequest("GET", "/size?name="+tc.name, nil)
		w := httptest.NewRecorder()
		h.ServeHTTP(w, req)
		if w.Code != tc.code || w.Body.String() != tc.body {
			t.Errorf("%s: got %d %q", tc.name, w.Code, w.Body.String())
		}
	}
}
```

`[]struct{...}{...}` 这里两对大括号挨在一起，我就从中间那个 `}{` 分开看。前面是切片里每个元素的类型，有 name、code、body 三个字段。后面一行填一组，`for _, tc := range cases` 每次拿一组出来。

[httptest](https://pkg.go.dev/net/http/httptest) 这里用到两个函数。`NewRequest` 构造请求，`NewRecorder` 拿来当上一段的 w，往里面写了什么都可以再读出来。

这样直接调 [h.ServeHTTP(w, req)](https://pkg.go.dev/net/http#HandlerFunc.ServeHTTP) 就行，不用启动服务。这里连路由都没经过，所以哪怕 `/size` 忘了注册，测试也能过。

<details>
<summary>三个用例里单独留了个空文件</summary>

如果只测 `go.zip` 和 `missing.zip`，拿文件大小是否大于 0 来判断文件存不存在，这两个用例都能过。加上 `empty.zip` 才能测出来。

</details>

还有个地方得记一下。这里传进去的 Index 只用来读。换成最开始那个 `*Mirror`，多个请求共用一个 m 的话，查文件的时候还会一起改 `m.Hits`。这个计数得做同步。上面三个用例挨个跑，测不出这个问题。

## 6. goroutine 和 channel

`stream.go` 一次传一组文件名进去，查到一个就把大小发出来，没找到的跳过。

```go
package main

import "context"

func sizes(ctx context.Context, idx Index, names []string) <-chan int64 {
	out := make(chan int64)
	go func() {
		defer close(out)
		for _, name := range names {
			n, ok := idx.Size(name)
			if !ok {
				continue
			}
			select {
			case out <- n:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}
```

我把收发放一起记，顺着箭头从右往左看。

- `out <- n` 把 n 发到 out 里。
- `n := <-out` 从 out 里取个值赋给 n。

函数返回值里的 `<-chan int64` 是类型，意思是拿到这个 channel 的人只能从里面收数据。

`go func() { ... }()` 最后那对括号是调用这个匿名函数。前面加了 go，它就在另一个 goroutine 里跑，外面的 sizes 可以先把 out 返回去。

这里 `defer close(out)` 写在匿名函数里面，关 channel 要等这个匿名函数退出，跟外面那句 `return out` 没关系。

<details>
<summary>只想取第一个结果的时候</summary>

比如第一个文件查到了，后面的我都不要了。这里的 out 没设缓冲，下次再查到文件，没人接收，发送的那个 goroutine 就一直等在 `select` 那里，连 `defer close(out)` 都执行不到。

所以后面的测试里有个 `cancel()`。调用以后，`<-ctx.Done()` 这个分支就可以走了，里面的函数能 return。

如果刚好也有人在接收，两个分支都能走，Go 会随机选一个。取消没有优先权。

</details>

## 7. 从 channel 里取值

`stream_test.go` 里用的还是这三个文件，空文件放在第一个。

```go
package main

import (
	"context"
	"testing"
)

func TestSizes(t *testing.T) {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()
	idx := Index{"empty.zip": 0, "go.zip": 42}
	out := sizes(ctx, idx, []string{"empty.zip", "missing.zip", "go.zip"})

	if n, ok := <-out; !ok || n != 0 {
		t.Fatalf("first: %d %t", n, ok)
	}
	if n, ok := <-out; !ok || n != 42 {
		t.Fatalf("second: %d %t", n, ok)
	}
	if n, ok := <-out; ok {
		t.Fatalf("unexpected: %d", n)
	}
}
```

这里的 `n, ok := <-out` 跟之前查 map 的写法很像。map 里的 ok 表示有没有这个键，channel 里的 ok 表示这次有没有收到发过来的值。

<details>
<summary>三次接收的结果</summary>

第一次 `0 true`，收到了空文件的大小。

第二次 `42 true`。中间那个 `missing.zip` 在发送的时候就被跳过了。

第三次 `0 false`，channel 关了，里面也没东西可读了。这个 0 是 int64 的零值。

</details>

如果只想把结果读完，写 `for n := range out` 就行。这里分三次读是为了看每次的 ok。

前面七段 `package main` 的代码按各自的文件名放在同一个空目录里，只用了标准库。

```bash
go run main.go
go test -v -timeout 5s *.go
```

## 8. 改一下 Index.Size

比如 AI 把判断文件存不存在的地方改成下面这样。

```diff
 func (idx Index) Size(name string) (int64, bool) {
-	n, ok := idx[name]
-	return n, ok
+	n := idx[name]
+	return n, n > 0
 }
```

这种改法跑 `go run main.go` 看不出来。main 用的是 `(*Mirror).Size`，改的是 `Index.Size`。

换成 `go test -v *.go`，三个测试都没过。

<details>
<summary>截了下各自报错的那一行</summary>

```text
handler_test.go:25: empty.zip: got 404 "not found\n"
lookup_test.go:12: empty: got 0, empty.zip: file not found
stream_test.go:15: first: 42 true
```

`empty.zip` 大小是 0，`n > 0` 返回 false。lookup 报文件不存在，`GET /size?name=empty.zip` 也从原来的 200 变成了 404。

最后一行的 42 是 `go.zip` 的大小。批量查的时候，`empty.zip` 和 `missing.zip` 都被跳过了，排在第三的 `go.zip` 成了第一个结果。

</details>

## 备忘

| 写法 | 备注 |
| --- | --- |
| `[]*Mirror` | 切片里放的是指针，元素可能是 `nil`。 |
| `map[string][]byte` | key 是字符串，value 是字节切片。 |
| `idx, ok := s.(Index)` | 类型断言，看接口 s 里装的是不是 Index。前面写的 `Index(m.Files)` 是类型转换。 |
| `func first[T any](xs []T) (T, bool)` | 泛型。看着费劲的话，我就先把几个 T 都换成 string 读一遍。 |
| `if err := save(); err != nil` | 调 save，判断这次的 err。出了这个 if 就用不到这里声明的 err 了。 |

[A Tour of Go 的方法和接口](https://go.dev/tour/methods/1)、[泛型](https://go.dev/tour/generics/1)、[多个 goroutine 怎么收尾](https://go.dev/blog/pipelines)
