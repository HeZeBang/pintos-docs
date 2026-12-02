# Lab3: Virtual Memory

本实验在 Lab2 的用户程序支持之上实现虚拟内存：

1. Supplemental page table（SPT）；
2. Frame table 与页面替换；
3. 缺页处理与栈增长；
4. `mmap` / `munmap`；
5. 用户内存访问的安全性。

## 前置

需要先把 Lab2 的 `src/userprog`、`src/threads` 实现合并到本仓库；
否则 userprog 和 filesys/base 测试也不会通过。

## 快速开始

```bash
cd ~/pintos/src/vm
make
make check
```

public tests：113 个。完整要求见 [Your Tasks](your-tasks.md)。
