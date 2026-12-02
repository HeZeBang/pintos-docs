# Your Tasks

## Task 1: 索引式、可扩展文件

- inode 支持直接块和间接块；
- 文件可以增长到超过原来的固定长度；
- 处理空洞（sparse file）和 `seek` 越过 EOF；
- 正确维护空闲块位图。

## Task 2: 子目录

- 实现目录文件格式和目录项；
- 解析绝对/相对路径，支持 `.`、`..` 和连续斜杠；
- 支持创建、删除目录；
- 删除非空目录、删除当前目录等边界要正确。

## Task 3: Buffer cache

- 缓存磁盘扇区；
- 读命中直接返回，写操作更新缓存并按策略回写；
- 实现淘汰（clock 或 LRU）；
- `filesys_done()` 时刷回所有脏块。

## Task 4: 文件系统同步

- 多线程并发访问文件系统时保持一致；
- 目录项、inode、free-map、cache 的锁顺序要统一；
- 避免在持有锁时执行可能阻塞的 I/O。

## Task 5: 兼容性

- 原有 `tests/filesys/base` 必须继续通过；
- 不要破坏 Lab2 的 `open/read/write/close` 语义；
- 处理好 `create` / `remove` / `open` 的并发。
