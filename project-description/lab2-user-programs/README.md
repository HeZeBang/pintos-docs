# Lab2: User Programs

本实验让 PintOS 能运行用户程序：

1. 参数传递与进程启动栈；
2. 用户内存访问校验；
3. 13 个系统调用；
4. `exec` / `wait` 与进程资源回收；
5. 拒绝写可执行文件（rox）；
6. 进程终止消息。

## 前置

可以基于 Lab1 的代码，也可以使用干净骨架；Lab1 不是必需的。

## 快速开始

```bash
cd ~/pintos/src/userprog
make
make check
```

public tests：80 个。完整要求见 [Your Tasks](your-tasks.md)。
