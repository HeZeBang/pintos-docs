# Submission

## 提交内容

- `src/userprog/`，以及必要的 `src/threads/`、`src/lib/` 修改；
- 设计文档 `src/userprog/DESIGNDOC`。

## 流程

```bash
cd ~/pintos
git status
git add -A
git commit -m "lab2: ..."
git push
```

push 后运行 80 个 public tests：

- `tests/userprog` 66；
- `tests/userprog/no-vm` 1；
- `tests/filesys/base` 13。

## 检查

- `make` 无 error；
- `make check` 全绿；
- 除规定消息外没有额外调试输出；
- `origin` 指向自己的 `pintos-project2` 仓库。
