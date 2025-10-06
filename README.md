# Redis MQ

Redis MQ 是一个基于 Redis 后端实现的消息队列的轻量级 Go 语言库。它提供了两种类型的客户端：用于 Redis 发布订阅消息的 PubSub 客户端和基于列表的竞争客户端（CptClient）用于阻塞弹出操作的队列。

## 功能特性

- 使用 Redis 频道的 PubSub 消息传递
- 基于列表的队列和阻塞操作
- 简单易用的 API
- 基于 `github.com/redis/go-redis/v9` 构建
- 支持自定义 Redis 选项

## 安装

```bash
go get github.com/yourusername/redismq
```

## 使用方法

### PubSub 客户端 (PSubClient)

```go
package main

import (
    "fmt"
    redismq "github.com/yourusername/redismq"
)

func main() {
    // 创建连接到 localhost:6379 的默认客户端
    client := redismq.DefultClient()

    // 或者使用自定义选项创建
    options := &redismq.Options{
        Addr: "localhost:6379",
    }
    client = redismq.NewPSubClient(options)

    // 接收消息的处理函数
    handler := func(channel, message string) bool {
        fmt.Printf("收到 %s 的消息: %s\n", channel, message)
        return true // 继续监听
    }

    // 订阅频道
    err := client.Subscribe("mychannel", handler)
    if err != nil {
        panic(err)
    }

    // 在另一个 goroutine 或客户端中，发布消息
    // err = client.Publish("mychannel", "Hello World")
}
```

### 竞争客户端 (CptClient)

```go
package main

import (
    "fmt"
    redismq "github.com/yourusername/redismq"
)

func main() {
    // 创建默认的竞争客户端
    client := redismq.DefultCptClient()

    // 或者使用自定义选项创建
    options := &redismq.Options{
        Addr: "localhost:6379",
    }
    client = redismq.NewPCptClient(options)

    // 接收消息的处理函数
    handler := func(list, message string) bool {
        fmt.Printf("收到 %s 的消息: %s\n", list, message)
        return true // 继续监听
    }

    // 订阅（监听）作为队列的 Redis 列表
    err := client.Subscribe("myqueue", handler)
    if err != nil {
        panic(err)
    }

    // 在另一个 goroutine 或客户端中，发布消息
    // err = client.Publish("myqueue", "Hello World")
}
```

## API 参考

### PSubClient

- `DefultClient() *PSubClient` - 创建连接到 localhost:6379 的默认客户端
- `NewPSubClient(options *Options) *PSubClient` - 使用自定义 Redis 选项创建客户端
- `Publish(channel string, message interface{}) error` - 向 Redis 频道发布消息
- `Subscribe(channel string, handler HandlerFunc) error` - 订阅频道并处理传入的消息

### CptClient

- `DefultCptClient() *CptClient` - 创建连接到 localhost:6379 的默认客户端
- `NewPCptClient(options *Options) *CptClient` - 使用自定义 Redis 选项创建客户端
- `Publish(list string, message interface{}) error` - 将消息推送到 Redis 列表（LPUSH）
- `Subscribe(list string, handler HandlerFunc) error` - 从 Redis 列表弹出消息（BRPOP）并处理它们

### HandlerFunc

```go
type HandlerFunc func(string, string) bool
```

处理函数接收频道/列表名称和消息内容，返回 true 继续监听，返回 false 停止监听。

### Options

```go
type Options redis.Options
```

Redis 连接选项，支持 go-redis 库中的所有 redis.Options。

## 许可证

MIT