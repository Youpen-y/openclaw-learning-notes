# OpenClaw 学习笔记 - 第3讲：工具使用优先级

## 学习时间
- 2026-03-10 20:50

## 核心概念

### 工具优先级原则
OpenClaw 拥有丰富的工具集，但并非所有工具都适合所有场景。理解何时使用哪个工具，是高效使用 OpenClaw 的关键。

### 决策树
基于任务类型和上下文，快速选择最合适的工具。

## 工具分类与优先级

### 第一优先级：原生工具（Built-in Tools）

#### 为什么优先使用原生工具？
1. **更可靠**: 经过测试和验证
2. **更高效**: 针对特定场景优化
3. **更安全**: 有权限控制和隔离
4. **更一致**: 行为可预测

#### 常用场景

##### 文件操作
**✅ 使用原生工具**:
```javascript
// 读取文件
read({ path: "/path/to/file.txt" })

// 写入文件
write({ path: "/path/to/file.txt", content: "..." })

// 精确编辑
edit({ path: "/path/to/file.txt", oldText: "old", newText: "new" })
```

**❌ 不要使用 shell**:
```bash
# 不推荐
cat file.txt
echo "..." > file.txt
sed -i 's/old/new/g' file.txt
```

##### 会话管理
**✅ 使用原生工具**:
```javascript
// 创建子代理
sessions_spawn({ task: "...", runtime: "subagent" })

// 发送消息
sessions_send({ sessionKey: "...", message: "..." })

// 列出会话
sessions_list({ kinds: ["subagent"] })
```

##### 外部集成
**✅ 使用原生工具**:
```javascript
// Feishu 文档
feishu_doc({ action: "write", doc_token: "...", content: "..." })

// Feishu Bitable
feishu_bitable_create_record({ app_token: "...", table_id: "...", fields: {...} })

// 消息发送
message({ action: "send", channel: "telegram", target: "...", message: "..." })
```

##### 网络操作
**✅ 使用原生工具**:
```javascript
// 网页搜索
web_search({ query: "AI trends 2026" })

// 获取网页内容
web_fetch({ url: "https://example.com", extractMode: "markdown" })
```

### 第二优先级：技能工具（Skill Tools）

#### 何时使用技能工具？
当原生工具无法满足需求，或需要特定功能时：

##### 编码任务
**✅ 使用 coding-agent 技能**:
- 创建新功能或应用
- 审查 PR
- 重构大型代码库
- 需要文件探索的迭代编码

**❌ 不使用 coding-agent 技能**:
- 简单的一行修复（直接 edit）
- 读取代码（使用 read 工具）
- 工作在 ~/clawd 目录中

##### GitHub 操作
**✅ 使用 github 技能**:
- 交互式 Git 操作
- 需要 gh CLI 的任务
- PR 管理和审查

**✅ 使用 gh-issues 技能**:
- GitHub Issues 自动化处理
- 创建子代理实现修复并打开 PR
- 监控和处理 PR 评论

##### 文档和演示
**✅ 使用 pptx 技能**:
- 创建幻灯片、演示文稿
- 读取和解析 .pptx 文件
- 编辑现有演示文稿

**✅ 使用 summarize 技能**:
- 从 URL、播客或本地文件总结内容
- 转录 YouTube/视频（很好的后备方案）

##### 天气查询
**✅ 使用 weather 技能**:
- 获取当前天气和预报
- 支持 wttr.in 或 Open-Meteo

**❌ 不使用**:
- 历史天气数据
- 严重天气警报
- 详细气象分析

### 第三优先级：Shell 命令（exec）

#### 何时使用 exec？
1. **原生工具不支持**: 功能不在工具集中
2. **需要交互式 CLI**: 需要用户交互的命令
3. **复杂管道**: 需要多个命令组合的复杂操作
4. **调试和诊断**: 系统级别的操作

#### 使用 exec 的最佳实践

##### ✅ 适合的场景
```javascript
// 系统信息
exec({ command: "uname -a" })

// 进程管理
exec({ command: "ps aux | grep node" })

// 网络调试
exec({ command: "ping -c 3 8.8.8.8" })

// 包管理
exec({ command: "npm install axios" })

// 后台服务
exec({ command: "npm run dev", background: true })
```

##### ⚠️ 谨慎使用的场景
```javascript
// 文件删除 - 使用 trash 命令更安全
exec({ command: "trash /path/to/file" })  // ✅ 推荐
exec({ command: "rm -rf /path/to/file" })   // ❌ 不推荐

// 系统配置 - 先询问
exec({ command: "sudo apt-get update" })   // ⚠️ 需要确认

// 外部操作 - 先询问
exec({ command: "git push origin main" })  // ⚠️ 需要确认
```

##### ❌ 避免的场景
```javascript
// 有原生工具时不用 shell
exec({ command: "cat file.txt" })  // ❌ 用 read
exec({ command: "echo text > file" })  // ❌ 用 write
exec({ command: "curl https://url" })  // ❌ 用 web_fetch
```

#### exec 的高级用法

##### 后台执行
```javascript
// 启动后台任务
exec({
  command: "npm run dev",
  background: true
});

// 延迟后后台化（等待初始输出）
exec({
  command: "npm run dev",
  yieldMs: 5000  // 等待5秒
});
```

##### PTY（伪终端）模式
```javascript
// 需要 TTY 的 CLI
exec({
  command: "vim file.txt",
  pty: true
});
```

##### 超时控制
```javascript
// 设置超时
exec({
  command: "sleep 60",
  timeout: 30  // 30秒后终止
});
```

## 常见场景决策树

### 场景1：读取文件

```
需要读取文件内容？
│
├─ 文本文件 → read 工具
│   └─ 大文件需要分页 → read with offset/limit
│
└─ 二进制/图片 → read 工具（自动处理）
```

### 场景2：修改文件

```
需要修改文件？
│
├─ 精确替换已知内容 → edit 工具
│
├─ 完全重写文件 → write 工具
│
├─ 复杂重构 → coding-agent 技能
│   └─ 简单一行修改 → edit 工具
│
└─ 批量修改多个文件 → coding-agent 技能
```

### 场景3：执行代码

```
需要执行代码？
│
├─ 创建新功能/应用 → coding-agent 技能（subagent）
│
├─ 审查 PR → coding-agent 技能（临时目录）
│
├─ 重构代码库 → coding-agent 技能
│
├─ 简单查询 → 使用支持的语言解释器（如果可用）
│
└─ 调试问题 → 使用 exec 运行调试工具
```

### 场景4：网络请求

```
需要网络请求？
│
├─ 搜索信息 → web_search 工具
│
├─ 获取网页内容 → web_fetch 工具
│   └─ 需要交互 → browser 工具
│
├─ 调用 API → exec with curl
│
└─ 浏览器自动化 → browser 工具
```

### 场景5：消息发送

```
需要发送消息？
│
├─ OpenClaw 内部 → sessions_send 工具
│
├─ 外部平台 → message 工具
│   ├─ Telegram
│   ├─ Discord
│   ├─ Slack
│   ├─ WhatsApp
│   └─ 其他
│
└─ 邮件/推特 → 先询问（外部操作）
```

### 场景6：GitHub 操作

```
需要操作 GitHub？
│
├─ 查看状态 → github 技能（gh status）
│
├─ 管理 Issues → gh-issues 技能
│
├─ 管理 PR → github 技能（gh pr）
│
└─ 自动化工作流 → gh-issues 技能
```

## 实践要点

### 1. 检查工具可用性
```javascript
// 检查是否有原生工具
// 如果有，优先使用
// 如果没有，考虑技能或 exec
```

### 2. 考虑效率
- **原生工具** > **技能工具** > **exec**
- 原生工具通常更快、更可靠
- exec 需要启动子进程，开销较大

### 3. 安全考虑
- **隔离性**: 原生工具有更好的隔离
- **权限控制**: 原生工具有细粒度权限
- **输入验证**: 原生工具自动验证参数

### 4. 可维护性
- **可读性**: 使用原生工具更清晰
- **可调试**: 原生工具更容易调试
- **可移植**: 原生工具跨平台

## 常见错误

### 错误1：过度使用 exec
```javascript
// ❌ 不好的做法
exec({ command: "cat file.txt" })
exec({ command: "grep 'pattern' file.txt" })
exec({ command: "echo 'text' > file.txt" })

// ✅ 正确做法
read({ path: "file.txt" })
// 然后 AI 处理搜索
write({ path: "file.txt", content: "text" })
```

### 错误2：忽略工具限制
```javascript
// ❌ 忽略文件大小限制
read({ path: "large-file.txt" })  // 可能截断

// ✅ 正确做法
read({ path: "large-file.txt", offset: 1, limit: 1000 })
// 分页读取
```

### 错误3：不必要的使用 coding-agent
```javascript
// ❌ 不必要的
sessions_spawn({
  task: "在 config.json 中添加一行配置",
  runtime: "acp"
})

// ✅ 直接编辑
edit({ path: "config.json", oldText: "...", newText: "..." })
```

### 错误4：不询问就执行外部操作
```javascript
// ❌ 危险
exec({ command: "git push origin main" })
exec({ command: "npm publish" })

// ✅ 先询问
"我要推送到 GitHub，可以吗？"
```

## 工具对比表

| 任务 | 原生工具 | 技能工具 | exec | 推荐 |
|------|---------|---------|------|------|
| 读取文件 | read | - | cat | read ✅ |
| 写入文件 | write | - | echo > | write ✅ |
| 编辑文件 | edit | coding-agent | sed | edit ✅ |
| 搜索代码 | - | coding-agent | grep | coding-agent ✅ |
| 创建应用 | - | coding-agent | npm init | coding-agent ✅ |
| 审查 PR | - | coding-agent | gh diff | coding-agent ✅ |
| GitHub Issues | - | gh-issues | gh issue | gh-issues ✅ |
| 发送消息 | message | - | - | message ✅ |
| 网页搜索 | web_search | - | curl | web_search ✅ |
| 网页内容 | web_fetch | - | curl | web_fetch ✅ |
| 浏览器操作 | browser | - | puppeteer | browser ✅ |
| 系统信息 | - | - | uname | exec ✅ |
| 进程管理 | process | - | ps | process ✅ |
| 安装包 | - | - | npm install | exec ✅ |

## 学习路径

### 初学者
1. 熟悉常用原生工具
2. 理解何时使用 vs 不使用 exec
3. 学会检查工具参数和限制

### 进阶用户
1. 掌握关键技能工具（coding-agent, github）
2. 理解不同工具的性能差异
3. 学会组合使用多个工具

### 高级用户
1. 优化工具使用策略
2. 创建自定义技能
3. 贡献新工具到 OpenClaw

## 参考资源

### 官方文档
- 工具参考：https://docs.openclaw.ai/tools
- 技能市场：https://clawhub.com
- 贡献指南：https://github.com/openclaw/openclaw

### 技能文档
- coding-agent: `~/.nvm/versions/node/v24.0.1/lib/node_modules/openclaw/skills/coding-agent/SKILL.md`
- github: `~/.openclaw/workspace/skills/github/SKILL.md`
- gh-issues: `~/.nvm/versions/node/v24.0.1/lib/node_modules/openclaw/skills/gh-issues/SKILL.md`

## 总结

工具使用优先级原则：

1. **第一优先级**: 原生工具（Built-in Tools）
   - 更可靠、更高效、更安全
   - 优先用于文件、会话、外部集成、网络操作

2. **第二优先级**: 技能工具（Skill Tools）
   - 用于特定领域（编码、GitHub、文档等）
   - 避免在简单任务上过度使用

3. **第三优先级**: Shell 命令（exec）
   - 仅在原生工具不支持时使用
   - 谨慎用于外部操作和系统修改

关键实践：
- 总是检查是否有原生工具
- 考虑效率、安全性和可维护性
- 外部操作前先询问用户
- 使用正确的工具做正确的事

下一步：学习 subagent 使用规范和最佳实践
