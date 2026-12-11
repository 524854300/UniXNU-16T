# 续作：推送代码 + 触发编译

> 已完成：登录账号 524854300、生成 PAT、创建公开仓库 `https://github.com/524854300/UniXNU-16T`。
> 剩余：推送本地代码 → 触发 Actions → 下载产物。
> Token 已存于 `D:\m928q-9008\gh_token.txt`（40 字符，repo 权限，30 天有效）。

## 方式一：让"文档"代做（推荐）

新开一条消息说"继续推送"，并在弹出的**敏感操作授权**提示里点批准。
（本次请求因审批超时被系统锁定，必须新请求才能重试。）

## 方式二：你自己执行（两条命令，约 2 分钟）

打开 Git Bash：

```bash
cd "D:/m928q-9008/UniXNU-16T"
TOKEN=$(cat ../gh_token.txt)
git remote remove origin 2>/dev/null
git remote add origin "https://524854300:${TOKEN}@github.com/524854300/UniXNU-16T.git"
git branch -M main
GIT_TERMINAL_PROMPT=0 git push -u origin main
git remote set-url origin "https://github.com/524854300/UniXNU-16T.git"
```

若 push 报网络错，重跑一次即可（仓库已建好，不会重复创建）。

## 推送后（两种方式都要做）

1. 打开 `https://github.com/524854300/UniXNU-16T/settings/actions/general`
2. 拉到 **Workflow permissions** → 选 **Read and write** → Save
3. 打开 `https://github.com/524854300/UniXNU-16T/actions`
4. 选 `build-xnu-8796 (Meizu 16T)` → **Run workflow** → 绿色按钮确认
5. 等 20–40 分钟，在 Releases 下载 `kernel.development.cepheus` / `cust-payload.img`
6. 下载完告诉我，我帮你组 `fastboot boot` 镜像

## 敏感文件（完成后可删）

- `D:\m928q-9008\gh_token.txt`（Token）
- `D:\m928q-9008\gh_login.py`、`gh_cookies.txt`、`gh_login.html`、`gh_after_login.html`、`gh_pat_classic.html`（登录临时文件）
