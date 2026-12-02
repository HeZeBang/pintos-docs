# Coding Standards

- 使用 C99；不要依赖编译器扩展；
- 缩进、空格、命名遵循 PintOS 原有风格；
- 函数原型写在头文件，`static` 函数放在 `.c` 内；
- 不要使用 `strcpy`、`strcat`、`sprintf` 等不安全函数；
- 内核栈只有约 4KB，不要声明大的局部数组；
- 注释解释“为什么”，不要重复代码表面含义；
- 提交前确保 `make` 无 warning 新增（原有 warning 除外）。
