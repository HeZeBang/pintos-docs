# Background

## 页面与帧

- **页（page）**：虚拟地址空间中的 4KB 单位；
- **帧（frame）**：物理内存中的 4KB 单位；
- 页表负责虚拟页到物理帧的映射；
- SPT 记录每个虚拟页的来源（可执行文件、栈、mmap、swap 等）。

## 缺页

访问未映射或不在内存的页时触发 page fault。内核需要：

1. 在 SPT 中找到对应条目；
2. 分配/换入一个帧；
3. 更新页表；
4. 返回用户态重新执行指令。

## 栈增长

用户栈从 `PHYS_BASE` 向下增长。缺页地址在栈的合理范围内时，可以分配新页；
明显越界的地址必须终止进程。

## mmap

`mmap(fd, addr)` 把文件映射到地址空间；`munmap` 解除映射并在必要时回写脏页。

## 关键文件

| 文件 | 作用 |
|---|---|
| `vm/page.c/.h` | SPT、缺页处理 |
| `vm/frame.c/.h` | 帧表、替换 |
| `vm/swap.c/.h` | swap 槽位 |
| `userprog/process.c` | 加载、栈、mmap |
| `userprog/exception.c` | page fault 入口 |
