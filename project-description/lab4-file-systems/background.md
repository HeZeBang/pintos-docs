# Background

## 基础文件系统

- 文件大小创建时固定；
- 数据必须连续存放；
- 无子目录，文件名 ≤ 14 字符，文件数 ≤ 16；
- 没有内部同步，也没有缓存。

## inode

inode 记录文件元数据和数据块位置。基础实现只有一个直接块范围；
Lab4 需要支持直接块、间接块和文件增长。

## 目录

基础实现只有根目录。子目录需要：

- 目录项（名字 → inode）；
- 路径解析；
- `.` 和 `..`；
- 删除目录时的检查。

## Buffer cache

在内存中缓存磁盘扇区，减少真实 I/O；需要处理读命中、写回、淘汰和一致性。

## 关键文件

| 文件 | 作用 |
|---|---|
| `filesys/inode.c` | inode、块映射、文件增长 |
| `filesys/directory.c` | 目录项与路径 |
| `filesys/filesys.c` | 创建/打开/删除 |
| `filesys/cache.c` | 新增的 buffer cache |
| `filesys/free-map.c` | 空闲块管理 |
