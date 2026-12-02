# Environment Setup

## 实验环境

课程实验运行在 Lingke 平台的 Docker 虚拟机中。镜像只包含工具链和 SSH，
不包含 PintOS 源码；代码从课程 Gitea clone。

- Gitea：<http://10.15.29.22:3000>
- SSH：`root` / `root`，工作目录 `/home/student`
- 工具链：`gcc`（multilib）、`make`、`qemu-system-i386`、`gdb`、`perl`

## 初始化自己的仓库

每个 Lab 有独立仓库：

| Lab | 仓库名 |
|---|---|
| Lab1 | `pintos-project1` |
| Lab2 | `pintos-project2` |
| Lab3 | `pintos-project3` |
| Lab4 | `pintos-project4` |

第一次进入虚拟机：

```bash
lab-setup
```

它会 clone：

```text
http://10.15.29.22:3000/<你的用户名>/<LAB_REPO>.git
```

到 `~/pintos`，并配置 `user.name`、`user.email`、`pull.rebase` 和凭据保存。
第一次会提示输入 Gitea 用户名 / 密码（或访问令牌）。

如果仓库还不存在，先打开对应模板仓库，点 **Use this template**：

- <http://10.15.29.22:3000/cs130-26fa/pintos-project1>
- <http://10.15.29.22:3000/cs130-26fa/pintos-project2>
- <http://10.15.29.22:3000/cs130-26fa/pintos-project3>
- <http://10.15.29.22:3000/cs130-26fa/pintos-project4>

## 手动 clone

```bash
cd ~
git clone http://10.15.29.22:3000/<你的用户名>/<LAB_REPO>.git pintos
cd pintos
git config user.name  "<你的用户名>"
git config user.email "<你的用户名>@shanghaitech.edu.cn"
git config pull.rebase true
git config credential.helper store
```

## 目录

```text
~/pintos/
├── src/
│   ├── threads/     # Lab1
│   ├── userprog/    # Lab2
│   ├── vm/          # Lab3
│   ├── filesys/     # Lab4
│   └── tests/       # 不要修改
├── doc/
└── README.md
```

> 不要 `git init` 新仓库，不要把官方 PintOS 仓库加为 remote。
> 虚拟机不是提交物，Gitea 仓库才是。

## 常见问题

**`lab-setup` 提示仓库不存在**
先 Use this template 创建自己的仓库，或者确认用户名拼写。

**认证失败**
用户名是 Gitea 登录名；密码是课程发放的密码，也可以在 Gitea
`Settings → Applications` 生成访问令牌。

**`~/pintos` 已存在但不是 git 仓库**
`lab-setup` 会把它改名为 `pintos.orig.<时间>`，不会删除文件。
