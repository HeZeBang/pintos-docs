# Git Workflow

## 仓库模型

每个 Lab 一个独立仓库，历史互不共享：

```text
pintos-project1  →  Lab1
pintos-project2  →  Lab2
pintos-project3  →  Lab3
pintos-project4  →  Lab4
```

Lab3/Lab4 依赖前序 Lab 的代码，需要手动把 `src/userprog`、`src/threads` 等实现复制过来，
而不是把多个仓库 merge 在一起。

## 日常流程

```bash
cd ~/pintos
git status
git add -A
git commit -m "lab2: implement read/write"
git push
```

第一次 push 后，Gitea Actions 会运行 public tests。

## 规则

- 只提交源码，不提交 `build/`、`*.o`、`*.d`、`*.dsk`；
- 不要让 `origin` 指向别人的仓库；
- 不要从官方 PintOS 仓库 `pull`，需要上游修改时让 TA 处理；
- 不要在虚拟机里另建一个 git 仓库再 push 到同一个 remote；
- 如果历史出问题，保留改动，重新 `lab-setup` 后把文件拷回。

## 检查提交

```bash
git remote -v
git log --oneline -3
git status
```

`origin` 应该指向：

```text
http://10.15.29.22:3000/<你>/pintos-project<N>.git
```
