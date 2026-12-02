# Your Tasks

## Task 1: Alarm Clock

把 `timer_sleep()` 改成阻塞实现：

- 在 `struct thread` 中记录唤醒 tick；
- 睡眠线程进入阻塞状态，不参与调度；
- 在 `timer_interrupt()` 中唤醒到期的线程；
- 禁止任何形式的忙等待（循环调用 `thread_yield()`）。

## Task 2: Priority Scheduling

1. 就绪队列按优先级选择最高优先级线程；
2. 新线程/优先级变化时，必要时立即抢占当前线程；
3. 实现优先级捐赠：
   - 高优先级线程等待锁时，把优先级捐给持有者；
   - 支持多重捐赠和嵌套捐赠；
   - 释放锁时正确恢复优先级；
4. 实现 `thread_set_priority()` / `thread_get_priority()`。

## Task 3: Advanced Scheduler

启用 `-mlfqs` 时使用 4.4BSD 调度器：

```text
priority   = PRI_MAX - (recent_cpu / 4) - (nice * 2)
recent_cpu = (2*load_avg)/(2*load_avg+1) * recent_cpu + nice
load_avg   = (59/60)*load_avg + (1/60)*ready_threads
```

- 使用 17.14 定点数，不能使用浮点；
- 每 4 个 tick 更新优先级，每秒更新 `recent_cpu` 和 `load_avg`；
- `-mlfqs` 下忽略 `thread_set_priority()` 和优先级捐赠。
