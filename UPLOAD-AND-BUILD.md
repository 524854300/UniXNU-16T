# UniXNU-16T — 上传 GitHub 并触发云端编译（逐步操作）

> 唯一需要你在 PC 上做的一步（约 5 分钟）。本机无 GitHub 账号凭据，无法代劳。
> 全程不碰手机；编译产物出来后，手机操作步骤见 `TODO-MEASURE.md`。

## 前提

- 一个 GitHub 账号（免费即可）
- 本仓库已初始化好 git（初始 commit `8393f88`，106 文件），无需再 `git init`

---

## 第 1 步：在 GitHub 建空仓库

1. 打开 https://github.com/new
2. Repository name 填 `UniXNU-16T`
3. **不要**勾选 "Add a README / .gitignore / license"（保持完全空仓库）
4. 点 Create repository
5. 复制页面给出的 HTTPS 地址，形如：
   `https://github.com/<你的用户名>/UniXNU-16T.git`

## 第 2 步：推送本地仓库

在本机 Git Bash 执行（用第 1 步的实际地址替换 `<你的用户名>`）：

```bash
cd "D:/m928q-9008/UniXNU-16T"
git remote add origin "https://github.com/<你的用户名>/UniXNU-16T.git"
git push -u origin main
```

若弹出登录：GitHub 已不支持密码，需用 **Personal Access Token（PAT）** 作为密码：
- 生成地址 https://github.com/settings/tokens → Generate new token (classic)
- 勾选 `repo` 权限，复制 token，粘贴为密码（不会显示，正常）

> 若 `main` 分支报错，先执行 `git branch -M main` 再 push。

## 第 3 步：触发编译

1. 浏览器打开 `https://github.com/<你的用户名>/UniXNU-16T/actions`
2. 左侧选 `build-xnu-8796 (Meizu 16T)`
3. 点右侧 **Run workflow** → 下拉里点绿色 **Run workflow**
4. 首次运行约 20–40 分钟（macOS-15 + Xcode 云端编译 83 个补丁）

## 第 4 步：确认编译权限（重要）

本 workflow 会创建 release 发布产物，需要写权限：

1. 仓库页面 → **Settings** → 左侧 **Actions** → **General**
2. 拉到 **Workflow permissions**
3. 选 **Read and write permissions** → Save
4. 若第 3 步已跑过且报权限错，改完后重新 Run workflow

## 第 5 步：下载产物

编译成功后，二选一：

- **Release 页**（推荐）：仓库主页右侧 **Releases** → `k8796-<run_id>` → 下载
  - `kernel.development.cepheus`（内核，约 17MB）
  - `cust-payload.img`（FAT16 payload，64MB）
  - `xnu-8796-kernel.zip`（打包）
- **Artifact**：Actions 运行页底部 `xnu-8796-kernel`（需登录，有效期 90 天）

> 本机代理对 GitHub release 下载曾返回 502/0 字节。若遇到：
> - 用 `https://nightly.link/<你的用户名>/UniXNU-16T/workflows/build-kernel-8796/main`（免登录直链）
> - 或换网络/手机热点重试

## 第 6 步：把结果告诉我

下载完成后告诉我，我据产物继续：
- 若拿到 `kernel.development.cepheus` → 我帮你组 `fastboot boot` 的 boot.img
- 若编译失败 → 把 Actions 日志末尾贴给我，我按报错改补丁/配置

---

## 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| push 报 `authentication failed` | 用了账号密码 | 改用 PAT 作密码 |
| Actions 页看不到 workflow | YAML 语法错或文件未在 `.github/workflows/` | 检查文件位置 |
| 编译报 patch 失败 | 换行符 CRLF | 仓库已含 `.gitattributes` 强制 LF，不应出现；若出现贴日志 |
| 报 `resource not accessible by integration` | workflow 权限只读 | 回到第 4 步改 read/write |
| release 资产下载 0 字节 | 本机代理问题 | nightly.link 或换网络 |
