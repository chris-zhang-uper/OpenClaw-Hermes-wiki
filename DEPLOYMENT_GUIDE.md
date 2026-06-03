# Raspberry Pi OpenClaw + Hermes 部署指南

> 完整项目方案请查看 [README.md](./README.md)

## 📋 目录

- [前置准备](#前置准备)
- [阶段一：环境检查](#阶段一环境检查)
- [阶段二：存储配置](#阶段二存储配置)
- [阶段三：Hermes 配置](#阶段三hermes-配置)
- [阶段四：OpenClaw 配置](#阶段四openclaw-配置)
- [阶段五：工作区文档](#阶段五工作区文档)
- [阶段六：服务配置](#阶段六服务配置)
- [阶段七：安全加固](#阶段七安全加固)
- [验证清单](#验证清单)

---

## 前置准备

### 硬件要求
- Raspberry Pi 4 (4GB) 或更高（推荐 Pi 5 + 8GB）
- 外置 SSD（≥ 256GB）
- 稳定电源

### 软件要求
- Raspberry Pi OS 64-bit (Bookworm)
- Node.js ≥ 22.x
- Python 3.x
- Git

### 获取凭证
1. OpenClaw 兼容的模型 API 凭证
2. 飞书开放平台应用凭证（App ID + App Secret）
3. 知识库来源的 API 凭证（可选）

---

## 阶段一：环境检查

### 1.1 系统信息检查

```bash
# 检查硬件
uname -m  # 应该输出 aarch64
cat /etc/os-release

# 检查内存
free -h  # 建议 ≥ 4GB
vcgencmd measure_temp  # 应该 < 70°C

# 检查 Node.js
node -v  # ≥ 22.x
npm -v
```

### 1.2 配置 Swap（如果需要）

```bash
# 检查当前 Swap
free -h | grep Swap

# 调整 Swap（如果 < 2GB）
sudo apt install -y dphys-swapfile
sudo sed -i 's/CONF_SWAPSIZE=.*/CONF_SWAPSIZE=2048/' /etc/dphys-swapfile
sudo dphys-swapfile setup
sudo dphys-swapfile swapon

# 验证
free -h | grep Swap
```

### 1.3 备份（可选但推荐）

```bash
# 如果已有配置，先备份
mkdir -p ~/backup-$(date +%Y%m%d)
# 复制关键文件到备份目录
```

---

## 阶段二：存储配置

### 2.1 挂载外置 SSD

```bash
# 检查设备
sudo fdisk -l
lsblk

# 格式化（如果是新盘，注意：这会清除数据！）
# sudo mkfs.ext4 /dev/sda1

# 挂载
sudo mkdir -p /mnt/knowledge-base
sudo mount /dev/sda1 /mnt/knowledge-base

# 验证挂载
df -h /mnt/knowledge-base
```

### 2.2 永久挂载配置

```bash
# 获取 UUID
sudo blkid /dev/sda1

# 编辑 fstab（备份先！）
sudo cp /etc/fstab /etc/fstab.backup
sudo nano /etc/fstab

# 添加一行（替换 YOUR_UUID）
# UUID=YOUR_UUID /mnt/knowledge-base ext4 defaults,noatime 0 2

# 测试挂载
sudo mount -a
```

### 2.3 创建目录结构

```bash
# 设置所有者
sudo chown -R $(whoami):$(whoami) /mnt/knowledge-base

# 创建目录
mkdir -p /mnt/knowledge-base/LLM_wiki
mkdir -p /mnt/knowledge-base/Attachments
mkdir -p /mnt/knowledge-base/backups
mkdir -p /mnt/knowledge-base/_incoming

# 验证
ls -la /mnt/knowledge-base/
```

---

## 阶段三：Hermes 配置

### 3.1 创建 Hermes 目录结构

```bash
mkdir -p ~/.hermes
cd ~/.hermes
```

### 3.2 配置状态管理

Hermes 状态可以用 SQLite 或纯 JSON。此项目使用简化的 JSON 方案：

```bash
# 创建状态文件模板
cat > ~/.hermes/state.json << 'EOF'
{
  "config": {},
  "state": {
    "last_crawl_time": null,
    "crawled_ids": []
  },
  "media_map": {},
  "logs": []
}
EOF

chmod 600 ~/.hermes/state.json
```

### 3.3 创建加密密钥（可选）

```bash
cd ~/.hermes
python3 -c "
from cryptography.fernet import Fernet
key = Fernet.generate_key()
with open('.encrypt_key', 'wb') as f:
    f.write(key)
print('✅ Encryption key generated')" 2>/dev/null || pip install cryptography

# 设置权限
chmod 600 ~/.hermes/.encrypt_key 2>/dev/null || true
```

---

## 阶段四：OpenClaw 配置

### 4.1 安装 OpenClaw

```bash
npm install -g openclaw

# 验证
openclaw --version
```

### 4.2 基础配置

```bash
# 身份配置
openclaw config set identity.name "Clawd" --json
openclaw config set identity.emoji "🦞" --json

# 工作区配置
openclaw config set agents.defaults.workspace "~/.openclaw/workspace" --json

# 模型配置（替换为您的模型）
openclaw config set agents.defaults.model "your-provider/your-model" --json
```

### 4.3 记忆搜索配置

```bash
# 混合检索
openclaw config set agents.defaults.memorySearch.hybrid.enabled true --json
openclaw config set agents.defaults.memorySearch.mmr.enabled true --json
openclaw config set agents.defaults.memorySearch.temporalDecay.enabled true --json
openclaw config set agents.defaults.memorySearch.temporalDecay.halfLifeDays 30 --json

# 知识库路径
openclaw config set agents.defaults.memorySearch.extraPaths '["/mnt/knowledge-base/LLM_wiki"]' --json
```

### 4.4 飞书通道配置

```bash
# 通道基础配置
openclaw config set channels.feishu.enabled true --json
openclaw config set channels.feishu.domain "feishu" --json
openclaw config set channels.feishu.connectionMode "websocket" --json

# 安全策略
openclaw config set channels.feishu.dmPolicy "pairing" --json
openclaw config set channels.feishu.groupPolicy "allowlist" --json

# 凭证（替换为您的值）
openclaw config set channels.feishu.accounts.default.appId "YOUR_APP_ID" --json
openclaw config set channels.feishu.accounts.default.appSecret "YOUR_APP_SECRET" --json
```

### 4.5 启动网关测试

```bash
# 启动
openclaw gateway start

# 或后台启动（使用 systemd，详见阶段六）
```

---

## 阶段五：工作区文档

### 5.1 创建工作区

```bash
mkdir -p ~/.openclaw/workspace
mkdir -p ~/.openclaw/workspace/memory
mkdir -p ~/.openclaw/workspace/bank
mkdir -p ~/.openclaw/workspace/skills
```

### 5.2 创建核心文档

创建以下文件（内容模板见 [WORKSPACE_TEMPLATES.md](./WORKSPACE_TEMPLATES.md)）：

```
~/.openclaw/workspace/
├── SOUL.md          # Agent 身份与准则
├── USER.md          # 用户信息
├── AGENTS.md        # 工作区规则
├── MEMORY.md        # 长期记忆
├── HEARTBEAT.md     # 心跳检查
├── TOOLS.md         # 工具笔记
└── IDENTITY.md      # 身份配置
```

### 5.3 初始化 Git（可选但推荐）

```bash
cd ~/.openclaw/workspace
git init

# 创建 .gitignore
cat > .gitignore << 'EOF'
*.db
*.log
*.tmp
.DS_Store
EOF

git add -A
git commit -m "Initial workspace setup"
```

---

## 阶段六：服务配置

### 6.1 安装 rclone（WebDAV）

```bash
# 安装 rclone
curl https://rclone.org/install.sh | sudo bash

# 验证
rclone version
```

### 6.2 创建 systemd 服务

#### OpenClaw 用户服务

```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/openclaw-gateway.service << 'EOF'
[Unit]
Description=OpenClaw Gateway
After=network.target

[Service]
Type=simple
ExecStart=/home/$(whoami)/.nvm/versions/node/$(node -v)/bin/node $(which openclaw) gateway start
Restart=always
RestartSec=10
Environment=NODE_OPTIONS=--max-old-space-size=512

[Install]
WantedBy=default.target
EOF
```

#### 知识库同步服务和定时器

创建类似的 systemd 服务用于同步和备份任务（根据需要）。

### 6.3 启用服务

```bash
# 重新加载配置
systemctl --user daemon-reload

# 启用并启动网关
systemctl --user enable --now openclaw-gateway.service

# 查看状态
systemctl --user status openclaw-gateway.service
```

---

## 阶段七：安全加固

### 7.1 文件权限设置

```bash
# Hermes
chmod 700 ~/.hermes
chmod 600 ~/.hermes/state.json 2>/dev/null
chmod 600 ~/.hermes/.encrypt_key 2>/dev/null
chmod 600 ~/.hermes/.env 2>/dev/null

# OpenClaw
chmod 700 ~/.openclaw
chmod 600 ~/.openclaw/openclaw.json 2>/dev/null

# 验证
ls -la ~/.hermes/
ls -la ~/.openclaw/
```

### 7.2 执行审批配置

```bash
cat > ~/.openclaw/exec-approvals.json << 'EOF'
{
  "policy": "allowlist",
  "allow": [
    "ls", "cat", "head", "tail", "grep", "find", "wc",
    "df", "du", "free", "top", "ps",
    "vcgencmd", "uptime", "date", "whoami",
    "python3", "node", "git", "rclone",
    "openclaw", "sqlite3", "curl", "wget"
  ],
  "deny": [
    "rm -rf /", "mkfs", "dd if=", "format",
    "shutdown", "reboot"
  ],
  "requireApproval": [
    "apt", "pip install", "npm install -g",
    "systemctl", "crontab"
  ]
}
EOF

chmod 600 ~/.openclaw/exec-approvals.json
```

---

## 验证清单

完成部署后，验证以下项目：

- [ ] 系统 Swap ≥ 2GB
- [ ] 外置 SSD 正常挂载
- [ ] OpenClaw 网关运行中
- [ ] 飞书通道能收发消息
- [ ] 工作区文档完整
- [ ] 文件权限安全设置
- [ ] 能搜索知识库内容

---

## 后续步骤

1. 运行首次知识库同步
2. 配置 Cron 定时任务
3. 设置监控和告警
4. 进行端到端功能测试

**完整详细方案请查看 [完整部署指南](./树莓派OpenClaw+Hermes完整部署方案.md)**
