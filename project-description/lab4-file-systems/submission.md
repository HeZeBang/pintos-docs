# Submission

## 提交内容

- `src/filesys/` 的修改与新增文件；
- `src/Makefile.build` 中加入 `filesys/cache.c`（如果新增）；
- 设计文档 `src/filesys/DESIGNDOC`。

## 流程

```bash
cd ~/pintos
git status
git add -A
git commit -m "lab4: ..."
git push
```

push 后运行 125 个 public tests：

- `tests/userprog` 66；
- `tests/filesys/base` 13；
- `tests/filesys/extended` 46。

## 检查

- `make` 无 error；
- `make -j1 check` 全绿；
- 不提交 `*.dsk`、`build/`；
- `origin` 指向自己的 `pintos-project4` 仓库。
