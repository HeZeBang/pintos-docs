# Background

## 用户程序如何运行

PintOS 从文件系统加载 ELF，建立用户地址空间，然后通过 `intr_exit` 进入用户态。
用户程序通过 `int $0x30` 陷入内核请求服务。

## 地址空间

- 用户空间：`0` 到 `PHYS_BASE`（默认 `0xc0000000`）；
- 内核空间：`PHYS_BASE` 以上，一对一映射物理内存；
- 每个进程有自己的页目录，切换进程时切换页表。

## 文件系统限制

- 无内部同步，系统调用必须串行化；
- 文件大小创建时固定，不能增长；
- 无子目录，文件名 ≤ 14 字符，文件数 ≤ 16；
- `filesys_remove()` 已实现 Unix 语义。

## 关键文件

| 文件 | 作用 |
|---|---|
| `userprog/process.c` | ELF 加载、进程创建/等待 |
| `userprog/syscall.c` | 系统调用入口 |
| `userprog/exception.c` | 异常/缺页 |
| `userprog/pagedir.c` | 页表操作 |
| `filesys/filesys.c`、`file.c` | 文件系统接口 |
