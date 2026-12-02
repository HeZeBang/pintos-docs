# Grading

## Public tests 与 hidden tests

- **Public tests**：仓库里的 `make check` 和 Gitea Actions，用于自测；
- **Hidden tests**：TA 侧的私有测试仓，覆盖更多边界和并发场景，决定最终成绩；
- **Design document**：每个 Lab 都需要填写设计文档，占一定比例；
- **Code quality**：课程可能对代码风格、模块化和注释评分。

## 评分权重（以 PintOS Grading 配置为参考）

### Lab1

| 部分 | 权重 |
|---|---|
| Alarm Clock | 20% |
| Priority Scheduling | 40% |
| Advanced Scheduler (MLFQS) | 40% |

### Lab2

| 测试组 | 权重 |
|---|---|
| userprog functionality | 28% |
| userprog robustness | 20% |
| no-vm（multi-oom） | 8% |
| filesys/base | 24% |
| hidden TA tests | 20% |

### Lab3

| 测试组 | 权重 |
|---|---|
| vm functionality | 50% |
| vm robustness | 15% |
| userprog functionality | 10% |
| userprog robustness | 5% |
| filesys/base | 20% |

### Lab4

| 测试组 | 权重 |
|---|---|
| filesys/extended functionality | 30% |
| filesys/extended robustness | 15% |
| filesys/extended persistence | 20% |
| filesys/base | 20% |
| userprog functionality | 10% |
| userprog robustness | 5% |

> 以上为 PintOS 测试部分的参考权重；设计文档与代码质量按课程最终通知计算。

## 学术诚信

- 不要复制网上的解答、往届代码或其他同学的代码；
- 可以讨论思路、调试方法，但不要交换代码；
- 引用任何参考实现或文档时请注明。
