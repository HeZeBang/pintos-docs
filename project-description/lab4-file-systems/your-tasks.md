# Your Tasks

## Task 1: 索引式、可扩展文件

- inode 支持直接块和间接块；
- 文件可以增长到超过原来的固定长度；
- 处理 `seek` 越过 EOF；是否支持 sparse file 可以按设计选择（两种策略都允许）；
- 正确维护空闲块位图。

## Task 2: 子目录

- 实现目录文件格式和目录项；
- 解析绝对/相对路径，支持 `.`、`..` 和连续斜杠；
- 支持创建、删除目录；
- 删除非空目录、删除当前目录等边界要正确。

## Task 3: Buffer cache

- 缓存磁盘扇区，cache 总大小不能超过 64 个扇区；
- 读命中直接返回，写操作更新缓存并按策略回写（write-behind）；
- 实现淘汰（clock 或 LRU），并周期性地写回脏块；
- 去掉 inode/文件代码里的 bounce buffer，直接通过 cache 拷贝数据；
- 实现 read-ahead（读到某块时预取下一块）；
- `filesys_done()` 时刷回所有脏块。

## Task 4: 文件系统同步

- 不能只依赖一把全局锁，应采用更细粒度的同步；
- 不同 cache 块、不同文件的读写应尽量并行；
- 同一文件的多个读、以及不扩展文件的多个写也应能并发；
- 目录项、inode、free-map、cache 的锁顺序要统一，避免死锁；
- 避免在持有锁时执行可能阻塞的 I/O。

## Task 5: 兼容性

- 原有 `tests/filesys/base` 必须继续通过；
- 不要破坏 Lab2 的 `open/read/write/close` 语义；
- 处理好 `create` / `remove` / `open` 的并发。
