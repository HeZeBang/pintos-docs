# Your Tasks

## Task 1: 参数传递

`process_execute("grep foo bar")` 按空格切词，第一个词是程序名，其余是参数；
连续空格等价单空格。启动栈布局必须精确：

- 参数字符串放在用户栈顶页；
- `argv[]` 指针数组 + NULL 哨兵；第一次压指针前把栈指针对齐到 4 字节；
- `argv`、`argc`、假返回地址；
- `esp` 指向假返回地址。

## Task 2: 用户内存访问

系统调用中的用户指针必须校验：

- 拒绝 NULL、未映射地址、`>= PHYS_BASE` 的地址；
- 拒绝跨页边界只映射一半的缓冲区；
- 出错时终止进程，不能泄漏锁或内存。

## Task 3: 系统调用

实现 `halt`、`exit`、`exec`、`wait`、`create`、`remove`、`open`、`filesize`、
`read`、`write`、`seek`、`tell`、`close`。

关键点：

- fd 0/1 是 console；每个进程独立的 fd 表；子进程不继承；
- `write(1)` 在 buffer 只有几百字节时用一次 `putbuf()` 写完；更大的 buffer 可以分段；
- 文件系统调用必须放在同一临界区；
- 系统调用号在用户栈顶，参数依次 +4，返回值写 `eax`。

## Task 4: exec / wait

- `exec` 加载失败返回 -1，父进程必须等子进程报告加载结果；
- `wait` 只等待直接子进程，每个子进程最多 wait 一次；
- 子进程无论是否被 wait，资源都必须释放；
- 进程可能先于父进程退出，也可能父进程先退出。

## Task 5: 拒绝写可执行文件

加载 executable 后调用 `file_deny_write()`，进程存活期间保持文件打开。

## Task 6: 终止消息

用户进程终止时打印：

```c
printf ("%s: exit(%d)\n", name, exit_code);
```

`name` 是传给 `process_execute()` 的完整名字，去掉命令行参数。
`halt` 不打印；内核线程不打印。
