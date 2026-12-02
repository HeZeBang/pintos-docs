# Debugging

## printf

最直接的方式，在关键路径打印状态。注意 `printf` 内部会经过锁和调度；
如果同步实现有 bug，可能触发内核 panic，此时优先用 GDB。

## GDB

```bash
cd ~/pintos/src/<lab>/build
pintos --gdb -v -k -T 120 --qemu -- -q run <test>

# 另一个终端
pintos-gdb kernel.o
(gdb) target remote localhost:1234
(gdb) b schedule
(gdb) c
```

常用断点：

- `schedule`、`thread_yield`：调度；
- `lock_acquire`、`sema_down`：同步；
- `page_fault`：Lab3；
- `inode_write_at`、`cache_write`：Lab4。

## Backtrace

内核 panic 会打印调用栈。可以用 `backtrace` 工具把地址翻译成函数：

```bash
cd ~/pintos/src/<lab>/build
backtrace kernel.o 0xc0029...
```

## 常见崩溃

- `PANIC ... assertion failed`：不变量被破坏，先看断言条件和调用栈；
- Triple fault / 反复重启：通常是从用户态返回时栈或页表错误；
- 卡住不退出：检查中断是否被长期关闭、锁是否死锁、`shutdown_power_off` 是否被调用。
