# Submission

## 提交内容

- `src/vm/` 新文件，以及 `src/userprog/`、`src/threads/` 的必要修改；
- `src/Makefile.build` 中加入 `vm_SRC`；
- 设计文档 `src/vm/DESIGNDOC`。

## 流程

```bash
cd ~/pintos
git status
git add -A
git commit -m "lab3: ..."
git push
```

push 后运行 113 个 public tests：

- `tests/userprog` 66；
- `tests/vm` 34；
- `tests/filesys/base` 13。

## 检查

- `make` 无 error；
- `make check` 全绿；
- 没有把 `build/` 或临时磁盘提交进去；
- `origin` 指向自己的 `pintos-project3` 仓库。
