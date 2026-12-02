# Suggestions

## 实现顺序

1. 参数传递；
2. 用户内存访问；
3. syscall 分派骨架；
4. `exit`；
5. `write(1)`；
6. `process_wait()` 真正阻塞；
7. `exec` / `wait`；
8. 文件类系统调用；
9. rox 和终止消息。

## 启动栈

先画好栈布局，再用 `hex_dump()` 对照。错一个字节就会缺页。

## 文件系统锁

所有 `filesys` 调用（包括 `process_execute` 的加载）都要串行化；
可以用一把全局锁，但注意不要在持有锁时触发可能缺页的用户内存访问。

## 资源回收

- fd 表、`struct thread`、页目录、子进程状态都要释放；
- 建议用信号量同步 `exec` 的加载结果；
- 用 `tid_t` 到 `pid_t` 的映射时，注意子进程退出后仍要能被 wait。
