# Build and Run

## 编译

每个 Lab 在自己的构建目录下编译：

| Lab | 目录 |
|---|---|
| Lab1 | `src/threads` |
| Lab2 | `src/userprog` |
| Lab3 | `src/vm` |
| Lab4 | `src/filesys` |

```bash
cd ~/pintos/src/<lab>
make
```

## 运行

```bash
cd ~/pintos/src/<lab>/build
pintos -v -k -T 60 --qemu -- -q run alarm-single
```

常用选项：

- `--qemu` / `--bochs`：选择模拟器；
- `-T 60`：wall-clock 超时；
- `-- -q`：内核执行完动作后退出；
- `--filesys-size=2`：临时文件系统大小（文件系统相关实验）。

## 文件系统

需要文件系统时，可以临时创建一个磁盘：

```bash
cd ~/pintos/src/userprog/build
pintos-mkdisk filesys.dsk --filesys-size=2
pintos -f -q
pintos -p ../../examples/echo -a echo -- -q
pintos -q run 'echo x'
```

也可以用一条命令完成：

```bash
pintos --filesys-size=2 -p ../../examples/echo -a echo -- -f -q run 'echo x'
```

`-p`（put）/ `-g`（get）在宿主机和模拟文件系统之间复制文件；
`ls`、`cat`、`rm` 是内核命令行动作。

## 用户程序示例

```bash
cd ~/pintos/src/examples && make
```

Lab2 之后可以在 PintOS 中运行 `echo`、`cat`、`ls` 等示例程序。
