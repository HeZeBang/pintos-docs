# Lab4: File Systems

本实验扩展 PintOS 的文件系统：

1. 索引式、可扩展文件；
2. 子目录；
3. Buffer cache；
4. 文件系统同步；
5. 保持既有功能兼容。

## 前置

需要先把 Lab2 的 `src/userprog`、`src/threads` 实现合并到本仓库；
Lab3 的 VM 不是必需项，`src/filesys/Make.vars` 默认关闭 `-DVM`。

## 快速开始

```bash
cd ~/pintos/src/filesys
make
make check
```

public tests：125 个。完整要求见 [Your Tasks](your-tasks.md)。
