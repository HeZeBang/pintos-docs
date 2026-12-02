# Submission

## 提交内容

- `src/threads/`、`src/devices/timer.c` 的源码修改；
- 设计文档（基于 `doc/threads.tmpl`）。

## 流程

```bash
cd ~/pintos
git status
git add -A
git commit -m "lab1: ..."
git push
```

push 后 Gitea Actions 会运行 27 个 public tests。

## 检查

- `make` 无 error；
- `make check` 的 27 个用例全部 PASS；
- `git status` 干净；
- `origin` 指向自己的 `pintos-project1` 仓库。
