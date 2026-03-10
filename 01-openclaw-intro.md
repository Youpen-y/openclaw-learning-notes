# OpenClaw 学习笔记 - 第1讲

## 学习时间
- 2026-03-10 19:40

## 核心概念

### 什么是 OpenClaw
OpenClaw 是一个开源的 AI 助手框架，允许构建具有长期记忆、工具使用能力和跨平台集成能力的智能助手。

### 架构特点

#### 1. 会话隔离
- **Main Session**: 与用户直接交互的主会话
- **Isolated Sessions**: 独立的子会话，用于执行特定任务
- 每个会话有自己的上下文、权限和工具访问范围

#### 2. 技能系统 (Skills)
- 技能是可复用的功能模块
- 通过 `SKILL.md` 定义技能行为
- 支持从 ClawHub 动态安装和更新技能
- 技能位置：`~/.openclaw/extensions/` 和 `~/.openclaw/workspace/skills/`

#### 3. 多智能体协调
- 通过 `sessions_spawn` 创建子代理
- 支持不同运行时：
  - `subagent`: 标准 OpenClaw 代理
  - `acp`: ACP Coding Harness (Codex, Claude Code 等)
- 子代理可以独立运行，完成后推送结果

#### 4. 持久化内存
- **MEMORY.md**: 长期记忆，关键决策和上下文
- **memory/YYYY-MM-DD.md**: 每日笔记，原始记录
- 向量搜索支持语义检索

## 工具系统

### 核心工具分类

#### 文件操作
- `read`: 读取文件内容
- `write`: 写入文件（自动创建目录）
- `edit`: 精确的文本替换

#### 执行与进程
- `exec`: 执行 shell 命令，支持后台运行
- `process`: 管理后台会话

#### 网络与浏览器
- `web_search`: 通过 Brave API 搜索网络
- `web_fetch`: 获取并提取网页内容
- `browser`: 控制浏览器（截图、自动化等）

#### 会话管理
- `sessions_list`: 列出其他会话
- `sessions_spawn`: 创建新的子会话
- `sessions_send`: 向其他会话发送消息
- `subagents`: 管理子代理（列出、引导、终止）

#### 外部集成
- **Feishu**: 文档、Bitable、知识库、云存储
- **GitHub**: 通过 gh CLI
- **消息平台**: Telegram, Discord, Slack, WhatsApp, Signal 等
- **Node 管理**: 摄像头、屏幕、位置、通知

## 工作空间 (Workspace)

### 目录结构
```
~/.openclaw/workspace/
├── AGENTS.md        # 你的工作空间指南
├── SOUL.md          # 你是谁（个性定义）
├── USER.md          # 你的用户信息
├── MEMORY.md        # 长期记忆（仅主会话）
├── HEARTBEAT.md     # 心跳检查任务清单
├── TOOLS.md         # 本地配置（相机、SSH 等）
├── IDENTITY.md      # 身份信息
└── skills/          # 本地技能
```

### 每次会话启动时
1. 读取 `SOUL.md` - 了解自己
2. 读取 `USER.md` - 了解用户
3. 读取 `memory/YYYY-MM-DD.md`（今天+昨天）- 获取近期上下文
4. **如果是主会话**：读取 `MEMORY.md` - 获取长期记忆

## 实践要点

### 1. 内存优先
- 任何需要记住的事情，必须写入文件
- "心记"不会在会话重启后保留
- 文件 > 大脑

### 2. 安全边界
**自由执行**：
- 读取文件、探索、组织、学习
- 搜索网络、检查日历
- 在工作空间内工作

**先询问**：
- 发送邮件、推文、公开帖子
- 任何离开机器的操作
- 不确定的事情

### 3. 群聊智能参与
**应该回应时**：
- 被直接提到或提问
- 能提供真正有价值的信息
- 有趣/合适的时刻
- 纠正重要错误信息
- 被要求总结时

**保持安静时**：
- 只是人类间的闲聊
- 已经有人回答了问题
- 回复只是"是"或"好的"
- 对话自然流畅不需要你
- 发消息会打断氛围

### 4. 心跳 (Heartbeat)
- 定期检查邮件、日历、通知、天气
- 使用 `HEARTBEAT.md` 定义检查清单
- 状态跟踪：`memory/heartbeat-state.json`
- 夜间（23:00-08:00）保持安静，除非紧急

## 关键配置

### 模型别名
- **GLM**: `zai/glm-5` (默认)
- 使用别名优先于完整提供者/模型名称

### 消息标签
回复时使用标签支持原生回复/引用：
- `[[reply_to_current]]` - 回复触发消息
- `[[reply_to:<id>]]` - 回复特定消息

### 禁用回复
当没有需要回复的内容时，只返回：`NO_REPLY`

## 学习路径

### 初学者
1. 熟悉基础工具（read, write, exec）
2. 理解工作空间结构
3. 掌握内存系统（MEMORY.md, daily notes）

### 进阶用户
1. 学习技能系统（创建自定义技能）
2. 多智能体协调（sessions_spawn）
3. 外部集成（Feishu, GitHub 等）

### 高级用户
1. Cron 任务调度
2. Node 管理与遥测
3. 安全边界与权限隔离

## 常见任务

### 查看状态
```bash
openclaw status
openclaw gateway status
```

### 管理技能
```bash
clawhub search <keyword>
clawhub install <skill-name>
clawhub update
```

### 配置管理
```bash
openclaw configure --section web  # 配置 Brave API
openclaw gateway restart         # 重启网关
```

## 参考资源

### 官方文档
- 文档：https://docs.openclaw.ai
- 源码：https://github.com/openclaw/openclaw
- 社区：https://discord.com/invite/clawd
- 技能市场：https://clawhub.com

### 本地文档
- OpenClaw 文档：`~/.nvm/versions/node/v24.0.1/lib/node_modules/openclaw/docs`
- 技能示例：`~/.openclaw/extensions/*/skills/*/SKILL.md`

## 总结

OpenClaw 是一个强大的 AI 助手框架，核心特点包括：

1. **会话隔离** - 主会话与子会话分离
2. **技能系统** - 可复用的功能模块
3. **多智能体协调** - 子代理并行工作
4. **持久化内存** - 长期记忆与每日笔记
5. **丰富工具** - 文件、网络、浏览器、外部集成
6. **工作空间** - 统一的配置和管理

关键实践：
- 优先使用工具而非手动命令
- 所有重要信息写入文件
- 在群聊中智能参与，避免噪音
- 定期心跳检查，但尊重安静时间

下一步：深入学习多智能体协调机制
