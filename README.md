# Raspberry Pi OpenClaw + Hermes 本地知识库系统

![License](https://img.shields.io/badge/license-MIT-green.svg)
![Platform](https://img.shields.io/badge/platform-Raspberry%20Pi%205-orange.svg)
![Node.js](https://img.shields.io/badge/node-%3E%3D22-blue.svg)

> 一个完全本地化的知识库智能体系统，在树莓派上运行，包含执行引擎(OpenClaw)、记忆模块(Hermes)和大容量存储，支持飞书交互和知识库管理。

## 📋 目录

- [项目简介](#-项目简介)
- [系统架构](#-系统架构)
- [核心功能](#-核心功能)
- [技术栈](#-技术栈)
- [系统要求](#-系统要求)
- [快速开始](#-快速开始)
- [部署指南](#-部署指南)
- [配置说明](#-配置说明)
- [安全加固](#-安全加固)
- [日常维护](#-日常维护)
- [常见问题](#-常见问题)
- [贡献指南](#-贡献指南)
- [许可证](#-许可证)

## 🚀 项目简介

本项目基于 **OpenClaw** 和 **Hermes** 构建了一套完整的本地知识库系统，运行在树莓派边缘设备上。系统实现了：

- **三位一体架构**：执行引擎(OpenClaw) + 记忆系统(Hermes) + 大容量存储(SSD)
- **飞书交互**：通过飞书机器人进行对话和任务管理
- **本地知识库**：支持Obsidian格式的Markdown知识库，WebDAV服务访问
- **自动化任务**：定时同步、系统监控、健康检查等
- **LLM_wiki知识系统接入**：实现知识内容的自动化处理与维基化管理

### 💡 核心特色

**OpenClaw-Hermes-wiki** 是一套完整的知识自动化处理系统，专注于：

- 🔄 **内容自动化导入**：支持原文档、视频、音频等多种格式内容的自动导入
- 📝 **智能处理转换**：通过 `/RAW` 目录进行预处理，自动解析和转换内容
- 🌐 **维基化管理**：将各类内容结构化编排成 wiki 条目
- ⚡ **全流程自动化**：从内容收录、处理到维基化发布的完整自动化工作流

## 🏗️ 系统架构

### 总体架构

```
                    ┌─────────────┐
                    │   用户端    │
                    │  (飞书App)  │
                    └──────┬──────┘
                           │
                           │ WebSocket
                           │
                    ┌──────▼──────┐
                    │  OpenClaw   │
                    │   Gateway   │
                    │  (执行层)   │
                    └──────┬──────┘
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
       │                   │                   │
┌──────▼──────┐     ┌──────▼──────┐    ┌──────▼──────┐
│   Hermes    │     │   工作区    │    │   外部SSD    │
│  (记忆层)   │     │  (文档系统) │    │  (存储层)    │
│ - state.db  │     │ - SOUL.md   │    │ - LLM_wiki/ │
│ - kanban.db │     │ - USER.md   │    │ - backups/  │
│ - 策略配置  │     │ - MEMORY.md │    │ - 知识库    │
└─────────────┘     └─────────────┘    └─────────────┘
```

### LLM_wiki知识系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                   LLM_wiki 知识系统工作流                           │
├─────────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────────┐    ┌──────────────┐    ┌───────────┐ │
│  │  /RAW 目录  │    │  内容处理层   │    │  Wiki输出  │ │
│  │   (原始内容)   │───▶│  (处理转换)   │───▶│ (结构化)  │ │
│  └──────────────┘    └──────────────┘    └───────────┘ │
│         │                   │                    │       │
│         ▼                   ▼                    ▼       │
│  ┌──────────────┐    ┌──────────────┐    ┌───────────┐ │
│  │ 文档采集器  │    │ 内容解析器  │    │ 维基化   │ │
│  │ - 文档    │    │ - 语义分析  │    │ - 分类   │ │
│  │ - 视频    │    │ - 提取摘要  │    │ - 索引   │ │
│  │ - 音频    │    │ - 去重   │    │ - 链接   │ │
│  └──────────────┘    └──────────────┘    └───────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │      OpenClaw-Hermes-wiki 自动化任务调度器              │  │
│  │      - 定时任务                                  │  │
│  │      - 工作流编排                             │  │
│  │      - 状态管理                             │  │
│  └────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 核心模块说明

| 模块 | 职责 | 技术实现 |
|------|------|---------|
| **OpenClaw Gateway** | 多通道对话入口、Agent 调度、Cron 任务 | Node.js + WebSocket |
| **Hermes** | 状态持久化、去重、策略管理 | SQLite + JSON 文件 |
| **工作区文档系统** | 身份定义、记忆管理、技能定义 | Markdown + Git |
| **知识库存储** | 知识内容持久化、WebDAV 访问 | ext4 SSD + rclone |
| **LLM_wiki采集器** | 原始内容收集与导入 | Python + 定时任务 |
| **内容处理层** | 内容解析、转换、去重 | OpenClaw 技能系统 |
| **维基化模块** | 结构化编排成 wiki 条目 | Markdown + 知识图谱 |

## ✨ 核心功能

### 1. 智能对话 Agent
- 📱 飞书通道支持（私聊/群聊）
- 🤖 可配置的 Agent 身份和行为
- 🔍 混合检索（语义+关键词）
- 🧠 长期记忆管理

### 2. LLM_wiki知识系统
- 📥 **多格式内容导入**：支持原文档、视频、音频等多种格式
- 📁 **/RAW目录处理**：原始内容的预处理和暂存
- 🔄 **内容自动处理**：内容解析、去重、摘要提取
- 🌐 **维基化管理**：结构化编排成wiki条目
- 🔗 **知识图谱关联**：内容之间的智能链接和索引
- ⚡ **全流程自动化**：从收录到发布的完整自动化工作流

### 3. 知识库管理
- 📄 Obsidian 格式知识库
- 🔄 自动增量同步
- 🔍 本地向量索引检索
- 🌐 WebDAV 只读访问

### 4. 自动化任务
- ⏰ Cron 定时任务
- 🔔 系统健康监控
- 💾 自动备份策略
- 🌡️ 硬件状态告警

### 5. 安全特性
- 🔒 权限最小化原则
- 🔐 Fernet 加密支持
- ⚙️ 执行命令白名单
- 📝 完整审计日志

## 📋 操作流程指南

### LLM_wiki内容处理工作流

```
1. 内容收录
   ├── 将各类内容放入 /RAW 目录
   ├── 支持文档、视频、音频等格式
   └── 通过OpenClaw任务触发处理

2. 预处理阶段
   ├── 内容格式检测和解析
   ├── 元数据提取和整理
   ├── 重复内容去重检测
   └── 初步质量检查

3. 内容处理转换
   ├── 语义分析和主题提取
   ├── 自动摘要生成
   ├── 关键词和标签识别
   └── 内容结构化处理

4. 维基化编排
   ├── 生成Markdown格式wiki条目
   ├── 建立内容之间的链接
   ├── 分类和目录整理
   └── 索引和搜索优化

5. 发布与更新
   ├── 推送到 LLM_wiki/ 目录
   ├── 更新向量索引
   ├── 通知知识库有新内容
   └── 记录处理日志
```

### 快速开始操作流程

#### 1. 准备内容
```bash
# 将原始内容放入 /RAW 目录
cd /path/to/knowledge-base
mkdir -p RAW
# 复制或移动您的内容到 RAW/ 目录
```

#### 2. 触发处理任务
通过飞书发送指令，或使用定时任务自动触发：
```bash
# 查看OpenClaw cron任务
openclaw cron list

# 手动触发处理
openclaw skill run llm_wiki_processor
```

#### 3. 查看处理结果
```bash
# 检查处理后的wiki条目
ls -la /path/to/knowledge-base/LLM_wiki/

# 查看处理日志
journalctl --user -u llm-wiki-processor -f
```

### 目录结构说明

```
/path/to/knowledge-base/
├── RAW/                    # 原始内容目录
│   ├── documents/         # 文档类内容
│   ├── videos/            # 视频内容
│   ├── audio/             # 音频内容
│   └── images/            # 图片内容
├── LLM_wiki/             # 处理后的wiki目录
│   ├── articles/         # wiki文章
│   ├── index/            # 索引文件
│   └── media/            # 媒体文件
├── logs/                 # 处理日志
└── config/               # 配置文件
```

## 🛠️ 技术栈

### 系统层级技术栈

| 层级 | 技术选择 |
|------|---------|
| **硬件** | Raspberry Pi 5 (8GB) + USB 3.0 SSD |
| **系统** | Raspberry Pi OS 64-bit Lite (Bookworm) |
| **运行时** | Node.js ≥ 22.x |
| **执行引擎** | OpenClaw |
| **记忆系统** | Hermes (SQLite + JSON) |
| **文件存储** | ext4 SSD |
| **WebDAV** | rclone |
| **版本控制** | Git |
| **进程管理** | systemd |

### LLM_wiki知识系统技术栈

| 模块 | 技术/库 | 用途 |
|------|--------|------|
| **内容解析** | Python 3.x | 通用处理框架 |
| **文档处理** | PyPDF2, python-docx | PDF和Word文档解析 |
| **视频处理** | OpenCV, moviepy | 视频帧提取和分析 |
| **音频处理** | whisper, pydub | 语音转文本和音频处理 |
| **文本处理** | nltk, jieba | 分词、摘要、关键词提取 |
| **向量索引** | sentence-transformers | 语义向量化和相似度搜索 |
| **Markdown生成** | python-markdown | Markdown格式wiki条目生成 |
| **任务调度** | OpenClaw Cron + Python | 自动化工作流编排 |
| **状态管理** | Hermes state.db | 处理进度和状态追踪 |

### 可选增强技术

| 技术 | 用途 |
|------|------|
| **OCR** | Tesseract OCR | 图片文本提取 |
| **知识图谱** | NetworkX | 内容关联和图谱构建 |
| **搜索引擎** | Elasticsearch | 高级全文搜索（可选） |
| **缓存层** | Redis | 提升访问速度（可选） |

## 💻 系统要求

### 最低配置
- **硬件**: Raspberry Pi 4 (4GB) 或更高
- **内存**: 4GB 或更高 (建议 8GB)
- **Swap**: ≥ 2GB
- **存储**: 外置 SSD ≥ 256GB
- **网络**: 稳定的互联网连接

### 推荐配置
- **硬件**: Raspberry Pi 5 (8GB)
- **内存**: 8GB
- **Swap**: 2GB
- **存储**: NVMe SSD ≥ 512GB
- **网络**: 以太网连接

## ⚡ 快速开始

### 前置条件
1. 已安装 Node.js ≥ 22.x
2. 已配置好飞书应用凭证
3. 已挂载外置 SSD

### 快速安装步骤

```bash
# 1. 安装 OpenClaw
npm install -g openclaw

# 2. 配置基本设置
openclaw config set identity.name "Clawd"
openclaw config set agents.defaults.model "your-model-provider/model-name"
openclaw config set agents.defaults.workspace "~/.openclaw/workspace"

# 3. 配置飞书通道
# (详见部署指南)

# 4. 启动网关
openclaw gateway start
```

## 📖 部署指南

完整的部署分为 10 个阶段，详见 [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)。

### 简要阶段概览

| 阶段 | 内容 | 预估时间 |
|------|------|---------|
| 1️⃣ | 环境检查与基线确认 | ~15min |
| 2️⃣ | 外置 SSD 挂载与知识库目录构建 | ~20min |
| 3️⃣ | Hermes 系统加固 | ~30min |
| 4️⃣ | OpenClaw 配置优化 | ~30min |
| 5️⃣ | 工作区文档体系建设 | ~30min |
| 6️⃣ | WebDAV 服务配置 | ~15min |
| 7️⃣ | systemd 服务配置 | ~20min |
| 8️⃣ | 系统安全加固 | ~10min |
| 9️⃣ | 首次全量同步与端到端验证 | ~30min |
| 🔟 | Cron 定时任务配置 | ~10min |

## ⚙️ 配置说明

### OpenClaw 主要配置项

配置文件位于 `~/.openclaw/openclaw.json`：

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.openclaw/workspace",
      "model": "your-model-provider/model-name",
      "memorySearch": {
        "hybrid": { "enabled": true },
        "mmr": { "enabled": true },
        "temporalDecay": { 
          "enabled": true, 
          "halfLifeDays": 30 
        },
        "extraPaths": ["/path/to/knowledge-base"]
      },
      "compaction": {
        "reserveTokensFloor": 20000,
        "memoryFlush": {
          "enabled": true,
          "softThresholdTokens": 4000
        }
      }
    }
  },
  "channels": {
    "feishu": {
      "enabled": true,
      "dmPolicy": "pairing",
      "groupPolicy": "allowlist",
      "accounts": {
        "default": {
          "appId": "YOUR_APP_ID",
          "appSecret": "YOUR_APP_SECRET"
        }
      }
    }
  }
}
```

### 工作区文档体系

```
~/.openclaw/workspace/
├── SOUL.md          # Agent 身份与核心准则
├── USER.md          # 用户信息与偏好
├── AGENTS.md        # 工作区规则
├── MEMORY.md        # 长期记忆 (≤ 2000 token)
├── HEARTBEAT.md     # 心跳检查清单
├── TOOLS.md         # 工具与环境笔记
├── IDENTITY.md      # 身份配置
├── memory/          # 每日日志目录
│   └── 2026-06-03.md
├── bank/            # 结构化记忆
└── skills/          # 技能目录
```

## 🔒 安全加固

### 1. 文件权限设置

```bash
# 保护敏感文件
chmod 700 ~/.hermes
chmod 700 ~/.openclaw
chmod 600 ~/.hermes/state.db
chmod 600 ~/.hermes/.env
chmod 600 ~/.openclaw/openclaw.json
```

### 2. 执行命令白名单

配置 `~/.openclaw/exec-approvals.json`：

```json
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
```

### 3. Fernet 加密（可选）

```bash
cd ~/.hermes
python3 -c "
from cryptography.fernet import Fernet
key = Fernet.generate_key()
with open('.encrypt_key', 'wb') as f:
    f.write(key)
print('Encryption key generated')"
chmod 600 .encrypt_key
```

## 🔧 日常维护

### 常用命令速查

```bash
# 网关管理
openclaw gateway status            # 查看状态
openclaw gateway restart           # 重启
systemctl --user restart openclaw-gateway

# 配置管理
openclaw config get <path>         # 查看配置
openclaw config set <path> <value> # 设置配置

# 记忆管理
openclaw memory status             # 索引状态
openclaw memory index --rebuild    # 重建索引
openclaw memory search "查询" --k 10

# Cron 管理
openclaw cron list                 # 列出任务
openclaw cron add ...              # 添加任务

# 系统监控
vcgencmd measure_temp              # CPU 温度
free -h                            # 内存
df -h /path/to/ssd                 # 磁盘
uptime                             # 运行时间

# 查看日志
journalctl --user -u openclaw-gateway -f  # 实时网关日志
```

### 推荐的 Cron 任务

| 任务 | 建议频率 | 说明 |
|------|---------|------|
| 知识库同步 | 每日一次 | 增量同步新内容 |
| 系统备份 | 每日一次 | 备份关键配置 |
| 温度监控 | 每 5 分钟 | 超过 70°C 告警 |
| 磁盘空间检查 | 每 6 小时 | 超过 80% 告警 |
| 索引重建 | 每周一次 | 优化检索性能 |

## ❓ 常见问题

### 安装与启动

**Q: `npm install -g openclaw` 在 ARM 上编译失败？**

A: 安装构建工具链后重试：
```bash
sudo apt install -y build-essential python3 make g++
```

**Q: OpenClaw 启动后立即退出？**

A: 检查配置文件语法：
```bash
openclaw config validate
```

### 飞书通道

**Q: 飞书收不到消息？**

A: 检查以下几点：
1. 应用是否已发布
2. 事件订阅是否配置了 `im.message.receive_v1`
3. 权限是否完整
4. 网关是否在运行

### 记忆系统

**Q: SQLite 报 `database is locked`？**

A: 启用 WAL 模式：
```bash
sqlite3 ~/.hermes/state.db "PRAGMA journal_mode=WAL;"
```

更多常见问题详见 [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)。

## 🤝 贡献指南

欢迎贡献代码、报告问题或提出改进建议！

### 开发环境设置

```bash
# 克隆项目
git clone https://github.com/your-username/pi-openclaw-hermes.git
cd pi-openclaw-hermes

# 开发流程...
```

## 📄 许可证

本项目采用 [MIT 许可证](./LICENSE)。

---

## 📚 相关资源

- [OpenClaw 官方文档](https://openclaw.ai/)
- [Raspberry Pi 官方文档](https://www.raspberrypi.com/documentation/)
- [rclone 文档](https://rclone.org/)

---

**感谢使用本项目！** 如果有问题，请提交 Issue。

**注意**: 本项目模板不包含任何 API 密钥或敏感信息，请自行配置。
