# 🚀 GitHub 仓库创建与上传指引

> 本地Git仓库已准备完毕！现在需要在GitHub上创建仓库并推送。

---

## ✅ 本地准备状态

- [x] 本地项目目录创建：`/home/chris/pi-openclaw-hermes`
- [x] 项目文件已准备（README.md, DEPLOYMENT_GUIDE.md, .gitignore）
- [x] Git仓库已初始化
- [x] 首次提交已完成

---

## 📋 步骤一：在 GitHub 上创建新仓库

### 1.1 登录 GitHub

访问：https://github.com/new

### 1.2 创建仓库信息

填写以下信息：

| 项目 | 建议值 | 说明 |
|------|--------|------|
| Repository name | `pi-openclaw-hermes` | 或您想要的名称 |
| Description | Raspberry Pi OpenClaw + Hermes 本地知识库系统 | （可选） |
| Public/Private | 您选择 | 公开或私有 |
| Initialize with | ❌ **不勾选** | 不要添加 README、.gitignore、License |

点击 **Create repository**

---

## 📋 步骤二：创建 Personal Access Token (PAT)

GitHub不再支持密码登录，需要使用 Token：

### 2.1 生成 Token

1. 访问：https://github.com/settings/tokens

2. 点击 **Generate new token** → **Generate new token (classic)**

3. 配置：
- Note: `pi-openclaw-hermes-push
- Expiration: 选择过期时间（建议 90 days）
- Scopes: ✅ 勾选 **repo** (完整仓库权限)

4. 点击 **Generate token**

5. **⚠️ 立即复制保存 Token（只显示一次！）

---

## 📋 步骤三：关联远程仓库并推送

在树莓派终端中执行以下命令（在 `/home/chris/pi-openclaw-hermes` 目录下：

```bash
cd /home/chris/pi-openclaw-hermes

# 替换 YOUR_GITHUB_USERNAME 为您的GitHub用户名
# 替换 YOUR_REPO_NAME 为您的仓库名称
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME.git

# 推送到GitHub
git push -u origin main
```

### 3.1 认证信息

当提示输入用户名和密码时：
- Username: 您的 GitHub 用户名
- Password: **粘贴您刚才复制的 Personal Access Token

---

## 📋 完整示例

假设您的 GitHub 用户名是 `myusername`，仓库名是 `pi-openclaw-hermes：

```bash
cd /home/chris/pi-openclaw-hermes

# 1. 添加远程仓库
git remote add origin https://github.com/myusername/pi-openclaw-hermes.git

# 2. 推送
git push -u origin main
```

---

## 📋 验证成功

访问您的仓库页面，应该能看到：
- README.md
- DEPLOYMENT_GUIDE.md
- .gitignore

---

## 📋 可选：保存认证信息（可选）

如果不想每次输入 Token，可以临时保存：

```bash
# 配置凭据缓存1小时
git config --global credential.helper 'cache --timeout=3600'
```

或者永久保存（仅在安全环境下）：
```bash
git config --global credential.helper store
```

---

## ⚠️ 安全提醒

1. **永远不要**把 Token 提交到仓库中
2. Token 有过期时间，记得定期更新
3. 只赋予必要的权限范围
4. 使用后可以随时在 https://github.com/settings/tokens 撤销 Token

---

## 🎉 完成后

完成后您的项目就公开（或私有）托管在 GitHub 上了！
