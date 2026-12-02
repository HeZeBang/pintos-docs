# Lab1: Threads

本实验在 PintOS 的最小线程系统上实现：

1. **Alarm Clock**：把忙等待的 `timer_sleep()` 改成阻塞睡眠；
2. **Priority Scheduling**：优先级调度、抢占与优先级捐赠；
3. **Advanced Scheduler**：4.4BSD 多级反馈队列（`-mlfqs`）。

## 交付物

- `src/threads/` 与 `src/devices/timer.c` 的修改；
- 设计文档（`doc/threads.tmpl` 填写后提交）。

## 快速开始

```bash
cd ~/pintos/src/threads
make
make check
```

public tests：27 个。完整要求见 [Your Tasks](your-tasks.md)。
