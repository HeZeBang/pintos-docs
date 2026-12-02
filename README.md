# 操作系统课程 · PintOS Labs

本网站是课程实验文档，覆盖 PintOS 的四个项目：线程、用户程序、虚拟内存和文件系统。
实验环境运行在课程 Lingke 平台上，代码托管在课程 Gitea。

**Gitea 内网地址：<http://10.15.29.22:3000>**

## 实验一览

| Lab | 主题 | 学生仓库 | public tests |
|---|---|---|---|
| Lab1 | Threads：调度、优先级、MLFQS | `pintos-project1` | 27 |
| Lab2 | User Programs：参数、系统调用、进程 | `pintos-project2` | 80 |
| Lab3 | Virtual Memory：分页、栈增长、mmap | `pintos-project3` | 113 |
| Lab4 | File Systems：索引文件、子目录、缓存 | `pintos-project4` | 125 |

每个 Lab 都有独立仓库，从对应的 course template 生成。学生不需要本地安装工具链：
登录 Lingke 虚拟机后运行 `lab-setup`，即可把自己的 Gitea 仓库 clone 到 `~/pintos`。

## 快速开始

1. 登录课程 Lingke 平台，进入对应 Lab 的虚拟机；
2. 第一次登录执行：

   ```bash
   lab-setup
   ```

3. 输入 Gitea 用户名 / 密码（或访问令牌）一次，之后 `git push` 不再询问；
4. 按 Lab 文档在 `~/pintos` 中实现并提交。

## 文档结构

- [Getting Started](getting-started/environment-setup.md)：环境、构建、测试、调试、Git 工作流、评分；
- [Project Description](project-description/lab1-threads/README.md)：四个 Lab 的完整要求；
- [Appendix](appendix/coding-standards.md)：编码规范、设计文档和参考资料。

## 参考

- Stanford CS140 PintOS：<https://web.stanford.edu/class/cs140/projects/pintos/>
- MIT 6.1810（xv6）课程组织方式：<https://pdos.csail.mit.edu/6.1810/>
- OSTEP：<https://pages.cs.wisc.edu/~remzi/OSTEP/>
