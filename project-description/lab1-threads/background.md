# Background

## 线程与调度

PintOS 每个线程有优先级 `PRI_MIN=0` 到 `PRI_MAX=63`，默认 `PRI_DEFAULT=31`。
`thread_create()` 创建线程，`schedule()` 选择下一个运行的线程。

基础调度器只做简单的轮转，不处理优先级抢占。

## 同步原语

- `semaphore`：计数信号量；
- `lock`：二元信号量 + 持有者信息；
- `condition`：条件变量；
- 优先级捐赠只需要对 `lock` 实现。

## 定时器

`timer_interrupt()` 每个 tick 被调用一次。`timer_sleep(ticks)` 当前用
`thread_yield()` 忙等待，需要替换成阻塞唤醒。

## 关键文件

| 文件 | 作用 |
|---|---|
| `threads/thread.c/.h` | 线程结构、调度、优先级 |
| `threads/synch.c/.h` | 锁、信号量、条件变量 |
| `devices/timer.c` | 时钟中断与睡眠 |
| `threads/init.c` | 内核初始化 |
