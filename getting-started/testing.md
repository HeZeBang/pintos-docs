# Testing

## 运行测试

```bash
cd ~/pintos/src/<lab>
make check
```

每个用例会生成：

- `build/tests/<suite>/<test>.output`：模拟器输出；
- `build/tests/<suite>/<test>.errors`：错误输出；
- `build/tests/<suite>/<test>.result`：`PASS` / `FAIL` 及原因。

按评分规则汇总：

```bash
make grade
```

## 用例规模

| Lab | public tests |
|---|---|
| Lab1 | 27 |
| Lab2 | 80 |
| Lab3 | 113 |
| Lab4 | 125 |

Lab2 = `tests/userprog` 66 + `tests/userprog/no-vm` 1 + `tests/filesys/base` 13；
Lab3 = `tests/userprog` 66 + `tests/vm` 34 + `filesys/base` 13（Lab3 不包含 `no-vm`）；
Lab4 = `tests/userprog` 66 + `filesys/base` 13 + `filesys/extended` 46。

## 并行与超时

- Lab1/Lab2/Lab3 可以用 `make -j4 check`；
- **Lab4 的 extended 测试共用 `tmp.dsk`，必须串行**：`make -j1 check`；
- 单个用例超时可以用 `TIMEOUT=240` 调整；
- 某些测试（MLFQS、VM、持久化）本来就慢，不要用很小的超时。

## CI

每次 push 会自动运行同一套 public tests，结果在 Gitea Actions。public tests 全绿不代表满分，
TA 侧还有 hidden 用例。
