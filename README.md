# go-taskqueue

手头一堆下载、转码任务想排着队跑，又不想为此架个 Redis 或消息队列。

## 用法

```
go-taskqueue -push "download=https://example.com/file.zip"
go-taskqueue -push "convert=output.mp4"
go-taskqueue -pop                        # 取出下一个任务
go-taskqueue -done 1 -fail 2             # 标记完成/失败
go-taskqueue -list                       # 列出全部
go-taskqueue -status pending             # 只看待处理
go-taskqueue -json                       # JSON 输出
```

数据存 `taskqueue.json`。
