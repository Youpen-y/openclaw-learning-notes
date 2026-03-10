# OpenClaw 学习笔记 - 第2讲：多智能体协调机制

## 学习时间
- 2026-03-10 20:34

## 核心概念

### 什么是多智能体协调
在 OpenClaw 中，可以通过创建多个独立的 AI 智能体（子代理）来并行处理不同的任务。主智能体负责任务分解和协调，子智能体负责执行具体任务。

### 为什么需要多智能体

#### 1. 任务分解
复杂任务可以拆分为多个子任务，每个子任务由专门的智能体处理：
- 一个智能体负责代码审查
- 另一个智能体负责文档编写
- 第三个智能体负责测试

#### 2. 并行执行
多个智能体可以同时工作，提高效率：
- 同时搜索多个信息源
- 并行处理多个文件
- 同时与多个外部系统交互

#### 3. 专业化
不同的智能体可以使用不同的模型、工具或配置：
- 编码任务使用更强的代码模型
- 文本摘要任务使用更快的模型
- 特定任务使用专门的工具

## sessions_spawn 工具详解

### 基本语法
```javascript
sessions_spawn({
  task: string,           // 任务描述（必需）
  label?: string,         // 会话标签
  runtime?: string,       // 运行时："subagent" | "acp"
  agentId?: string,       // 代理 ID
  model?: string,         // 模型覆盖
  thinking?: string,      // 推理级别
  cwd?: string,           // 工作目录
  timeoutSeconds?: number, // 超时时间
  runTimeoutSeconds?: number, // 运行超时
  mode?: string,          // 模式："run" | "session"
  thread?: boolean,       // 是否线程绑定
  cleanup?: string,       // 清理策略："delete" | "keep"
  sandbox?: string,       // 沙箱策略："inherit" | "require"
  attachments?: array,    // 附件
  attachAs?: object       // 附件挂载配置
})
```

### 关键参数详解

#### task (必需)
- **类型**: 字符串
- **说明**: 给子代理的任务描述
- **示例**: "审查 /home/user/project 的代码，找出潜在的安全问题"

#### runtime
- **类型**: `"subagent"` | `"acp"`
- **说明**: 运行时类型

**subagent**:
- 标准 OpenClaw 代理
- 访问完整的工具集
- 使用配置的默认模型
- 适合一般任务

**acp**:
- ACP Coding Harness
- 集成 Codex, Claude Code 等编码助手
- 专为编码任务优化
- 需要明确指定 `agentId`

#### mode
- **类型**: `"run"` | `"session"`
- **说明**: 会话模式

**run** (一次性):
- 执行任务后自动结束
- 适合一次性任务
- 资源清理更彻底

**session** (持久):
- 会话保持活动状态
- 可以多次交互
- 适合需要迭代的任务
- 结合 `thread: true` 用于 Discord 线程

#### cleanup
- **类型**: `"delete"` | `"keep"`
- **说明**: 完成后的清理策略

**delete**:
- 任务完成后删除会话
- 默认行为
- 适合一次性任务

**keep**:
- 保留会话用于后续检查
- 适合需要审计或回顾的任务
- 手动清理

#### thread
- **类型**: 布尔值
- **说明**: 是否绑定到聊天线程
- **用途**: 在 Discord 中创建线程会话
- **默认**: false

## 实践示例

### 示例1: 并行代码审查
```javascript
// 创建三个子代理同时审查不同的代码文件
const reviews = await Promise.all([
  sessions_spawn({
    task: "审查 src/api/routes.ts 的代码质量",
    runtime: "subagent",
    mode: "run"
  }),
  sessions_spawn({
    task: "审查 src/utils/helpers.ts 的代码质量",
    runtime: "subagent",
    mode: "run"
  }),
  sessions_spawn({
    task: "审查 src/models/schema.ts 的代码质量",
    runtime: "subagent",
    mode: "run"
  })
]);

// 等待所有审查完成并汇总结果
const results = await Promise.all(reviews);
console.log("代码审查结果:", results);
```

### 示例2: ACP 编码会话（Discord 线程）
```javascript
// 在 Discord 中创建一个绑定的编码会话
await sessions_spawn({
  task: "为这个项目添加用户认证功能",
  runtime: "acp",
  agentId: "codex",  // 使用 Codex
  mode: "session",
  thread: true,      // 绑定到 Discord 线程
  cwd: "/home/user/project"
});
```

### 示例3: 带附件的子代理
```javascript
// 创建子代理并传入代码文件
await sessions_spawn({
  task: "审查附件中的代码，提出改进建议",
  runtime: "subagent",
  mode: "run",
  attachments: [
    {
      name: "main.js",
      content: fs.readFileSync('/path/to/main.js', 'utf8'),
      encoding: 'utf8'
    }
  ]
});
```

### 示例4: 使用不同模型
```javascript
// 为特定任务使用更强的模型
await sessions_spawn({
  task: "优化这个算法的时间复杂度",
  runtime: "subagent",
  model: "zai/glm-5",  // 使用更强的模型
  mode: "run"
});
```

## subagents 工具详解

### 功能
管理已创建的子代理（列出、引导、终止）

### 操作

#### 列出子代理
```javascript
// 列出所有活动的子代理
await subagents({ action: "list" });

// 列出最近 N 分钟内创建的子代理
await subagents({
  action: "list",
  recentMinutes: 60
});
```

#### 引导子代理（Steer）
```javascript
// 向正在运行的子代理发送新指令
await subagents({
  action: "steer",
  target: "session-key-here",
  message: "请重点关注代码的性能优化"
});
```

#### 终止子代理
```javascript
// 终止特定的子代理
await subagents({
  action: "kill",
  target: "session-key-here"
});
```

## 会话管理工具

### sessions_list
列出其他会话（包括子代理）：
```javascript
// 列出所有会话
await sessions_list();

// 只列出特定类型的会话
await sessions_list({
  kinds: ["subagent", "acp"],
  limit: 10,
  activeMinutes: 60  // 只显示最近活跃的
});
```

### sessions_send
向其他会话发送消息：
```javascript
// 通过 sessionKey 发送消息
await sessions_send({
  sessionKey: "subagent-session-key",
  message: "请检查一下第50行的逻辑"
});

// 通过 label 发送消息
await sessions_send({
  label: "code-review-agent",
  message: "审查完成了吗？"
});
```

## 实践要点

### 1. 任务设计
- **明确目标**: 子代理的任务描述要清晰具体
- **边界定义**: 明确子代理的权限和职责
- **输出格式**: 指定期望的输出格式（JSON、Markdown等）

### 2. 资源管理
- **控制并发**: 避免创建过多子代理导致资源耗尽
- **超时设置**: 为长时间运行的任务设置合理的超时
- **清理策略**: 根据任务性质选择 `delete` 或 `keep`

### 3. 错误处理
- **超时监控**: 监控子代理是否超时
- **失败重试**: 对于幂等操作，可以实现重试逻辑
- **日志记录**: 记录子代理的执行状态和结果

### 4. 通信模式
- **单向推送**: 主代理 → 子代理（任务分配）
- **双向交互**: 主代理 ↔ 子代理（迭代优化）
- **结果收集**: 子代理 → 主代理（结果汇总）

## 常见场景

### 场景1: GitHub Issues 处理
```javascript
// 获取未处理的 issues
const issues = await getOpenIssues();

// 为每个 issue 创建子代理
const agents = issues.map(issue =>
  sessions_spawn({
    task: `修复 issue #${issue.number}: ${issue.title}`,
    runtime: "acp",
    agentId: "claude-code",
    mode: "run",
    cwd: projectPath
  })
);

// 等待所有修复完成
const results = await Promise.all(agents);
```

### 场景2: 文档生成
```javascript
// 同时生成多个文档
const docs = await Promise.all([
  sessions_spawn({
    task: "生成 API 文档",
    runtime: "subagent",
    mode: "run"
  }),
  sessions_spawn({
    task: "生成用户手册",
    runtime: "subagent",
    mode: "run"
  }),
  sessions_spawn({
    task: "生成架构设计文档",
    runtime: "subagent",
    mode: "run"
  })
]);
```

### 场景3: 代码审查工作流
```javascript
// 步骤1: 代码分析
const analysis = await sessions_spawn({
  task: "分析代码结构和依赖关系",
  runtime: "subagent",
  mode: "run"
});

// 步骤2: 并行审查多个模块
const reviews = await Promise.all([
  sessions_spawn({ task: "审查模块A", runtime: "subagent", mode: "run" }),
  sessions_spawn({ task: "审查模块B", runtime: "subagent", mode: "run" }),
  sessions_spawn({ task: "审查模块C", runtime: "subagent", mode: "run" })
]);

// 步骤3: 汇总结果
const report = await sessions_spawn({
  task: "汇总所有审查结果，生成报告",
  runtime: "subagent",
  mode: "run",
  attachments: [
    { name: "analysis.json", content: JSON.stringify(analysis) },
    { name: "reviews.json", content: JSON.stringify(reviews) }
  ]
});
```

## 最佳实践

### 1. 任务粒度
- **适中原则**: 任务不要太小（创建开销大），也不要太大（难以完成）
- **独立性**: 子代理任务应尽量独立，减少相互依赖
- **可测试**: 任务完成后应有明确的验证标准

### 2. 模型选择
- **性能优先**: 简单任务使用更快的模型（glm-4.7）
- **质量优先**: 复杂任务使用更强的模型（glm-5）
- **成本考虑**: 平衡性能和成本

### 3. 调试技巧
- **查看列表**: 使用 `subagents({ action: "list" })` 查看所有活动代理
- **日志输出**: 子代理应输出足够的日志以便调试
- **手动干预**: 使用 `subagents({ action: "steer" })` 进行手动引导

### 4. 安全考虑
- **权限隔离**: 子代理的权限应与任务匹配
- **沙箱模式**: 对于不受信任的代码使用 `sandbox: "require"`
- **资源限制**: 设置合理的超时和资源限制

## 与 ACP 集成

### ACP 简介
ACP (Agent Coding Protocol) 是 OpenClaw 的编码协议，集成了多个编码助手：
- **Codex**: OpenAI 的编码助手
- **Claude Code**: Anthropic 的编码助手
- **Pi**: Inflection AI 的编码助手

### 何时使用 ACP
- 代码编写和重构
- 架构设计
- 代码审查和优化
- Bug 修复
- 单元测试生成

### ACP vs Subagent
| 特性 | ACP | Subagent |
|------|-----|----------|
| 专用性 | 编码专用 | 通用任务 |
| 工具集成 | 深度集成编辑器 | 标准工具集 |
| 适用场景 | 编码任务 | 任意任务 |
| 配置 | 需要 agentId | 使用默认模型 |

## 学习路径

### 初学者
1. 理解单任务子代理的基本用法
2. 掌握 `sessions_spawn` 的基础参数
3. 学会监控子代理状态

### 进阶用户
1. 并行执行多个子代理
2. 使用 `subagents` 工具管理子代理
3. 实现复杂的工作流

### 高级用户
1. 与 ACP 深度集成
2. 优化任务调度和资源使用
3. 构建自动化的 CI/CD 工作流

## 参考资源

### 官方文档
- 会话管理：https://docs.openclaw.ai/tools/sessions_spawn
- 子代理管理：https://docs.openclaw.ai/tools/subagents
- ACP 集成：https://docs.openclaw.ai/concepts/acp

### 相关技能
- `coding-agent`: 委托编码任务给 Codex、Claude Code 或 Pi
- `gh-issues`: GitHub Issues 处理自动化

## 总结

多智能体协调是 OpenClaw 的强大功能，核心要点：

1. **任务分解**: 将复杂任务拆分为多个子任务
2. **并行执行**: 多个子代理同时工作，提高效率
3. **专业化**: 不同代理使用不同配置处理特定任务
4. **灵活调度**: 支持 run 和 session 两种模式
5. **丰富工具**: sessions_spawn、subagents、sessions_list、sessions_send

关键实践：
- 任务描述要清晰具体
- 控制并发数量，避免资源耗尽
- 设置合理的超时和清理策略
- 使用不同的运行时（subagent vs acp）
- 通过 subagents 工具进行动态管理

下一步：学习工具使用优先级和决策树
