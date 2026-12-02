# FAQ

**extended 测试大量失败，base 正常**
先确认 inode 文件增长、目录解析和 cache 都已实现；extended 依赖这些功能。

**`make check` 并行时互相干扰**
extended 测试共用 `tmp.dsk`，必须串行：`make -j1 check`。

**持久化测试失败**
检查 `filesys_done()` 是否刷回 cache，以及 inode/目录数据是否真正写到磁盘。

**删除当前目录/非空目录**
这些是 extended 的边界用例；需要检查目录项和引用计数。

**可以不做 buffer cache 吗？**
不可以。Buffer cache 是 Project 4 的正式要求（上限 64 个扇区，write-behind、淘汰和 read-ahead），评分也包含这部分。
