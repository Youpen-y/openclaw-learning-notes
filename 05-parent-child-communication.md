# OpenClaw 学习笔记 - 第5讲：父子会话通信机制

## 学习时间
- 2026-03-10 21:02

## 核心概念

### 父子会话关系
在 OpenClaw 中，主会话可以创建子会话，形成父子关系：
- **父会话 (Parent)**: 主会话，负责任务分解和协调
- **子会话 (Child)**: 由父会话创建的独立会话，执行具体任务

### 通信方向
通信是**双向**的：
1. **父 → 子**: 分配任务、提供参数、引导方向
2. **子 → 父**: 返回结果、报告进度、请求帮助

## 创建子会话（父 → 子）

### sessions_spawn 详解

#### 基本用法
```javascript
// 父会话创建子会话
const childSession = await sessions_spawn({
  task: "执行具体任务",
  runtime: "subagent",
  mode: "run"
});
```

#### 返回值
```javascript
// sessions_spawn 返回一个 Promise
// Promise 解析后返回子会话的信息
{
  sessionKey: "subagent-xxx",  // 会话唯一标识
  status: "running",           // 状态
  startTime: 1704931200000,    // 开始时间
  // ...
}
```

### 参数传递

#### 通过 task 参数
```javascript
{
  task: `
    执行代码审查，参数如下：
    - 项目路径: /home/user/project
    - 审查范围: src/api/
    - 重点关注: 安全漏洞、性能问题
    - 输出格式: JSON
  `
}
```

#### 通过 attachments 参数
```javascript
{
  task: "审查附件中的代码",
  attachments: [
    {
      name: "api.ts",
      content: "import express from 'express';...",
      encoding: "utf8"
    },
    {
      name: "config.json",
      content: JSON.stringify({ ... }),
      encoding: "utf8"
    }
  ]
}
```

#### 通过 cwd 参数
```javascript
{
  task: "分析当前目录的代码结构",
  cwd: "/home/user/project"  // 子会话的工作目录
}
```

#### 通过其他配置参数
```javascript
{
  task: "使用特定模型分析代码",
  model: "zai/glm-5",        // 模型覆盖
  thinking: "high",          // 推理级别
  timeoutSeconds: 300,       // 超时时间
  sandbox: "require"         // 沙箱要求
}
```

## 子会话返回结果（子 → 父）

### 返回机制

#### mode: "run" 时的返回
```javascript
// 父会话
const child = await sessions_spawn({
  task: "分析代码并返回 JSON",
  mode: "run"
});

// child 会包含子会话的返回结果
console.log("结果:", child.result);
```

#### 返回格式规范
```javascript
// 子会话应该返回结构化的数据
{
  success: true,
  data: {
    summary: "发现 3 个问题",
    issues: [
      { type: "SQL注入", severity: "high", line: 45 },
      { type: "性能问题", severity: "medium", line: 78 }
    ]
  },
  metadata: {
    startTime: "2026-03-10T21:02:00Z",
    endTime: "2026-03-10T21:05:00Z",
    duration: 180
  }
}
```

### mode: "session" 时的通信

#### 子会话保持活动
```javascript
// 父会话创建持久的子会话
const child = await sessions_spawn({
  task: "开始代码审查工作",
  mode: "session",  // 会话保持活动
  thread: false
});

// 子会话不会立即返回结果
// 需要通过 sessions_send 发送消息
```

## 动态通信（父 ↔ 子）

### sessions_send 工具

#### 基本用法
```javascript
// 父会话向子会话发送消息
await sessions_send({
  sessionKey: "subagent-xxx",  // 子会话的 sessionKey
  message: "请审查新增的文件"
});
```

#### 通过 label 发送
```javascript
// 创建时指定 label
await sessions_spawn({
  task: "开始代码审查",
  label: "code-reviewer",  // 便于引用
  mode: "session"
});

// 通过 label 发送
await sessions_send({
  label: "code-reviewer",
  message: "审查完成了吗？"
});
```

### 使用场景

#### 场景1: 任务调整
```javascript
// 父会话
const child = await sessions_spawn({
  task: "审查所有 API 路由",
  label: "code-reviewer",
  mode: "session"
});

// 发现只需要审查特定的路由
await sessions_send({
  label: "code-reviewer",
  message: "只审查 /api/users 和 /api/posts 路由"
});
```

#### 场景2: 增量更新
```javascript
// 父会话
const child = await sessions_spawn({
  task: "持续监控代码变更",
  label: "monitor",
  mode: "session"
});

// 定期发送变更信息
setInterval(async () => {
  const changedFiles = await getChangedFiles();
  if (changedFiles.length > 0) {
    await sessions_send({
      label: "monitor",
      message: `检测到 ${changedFiles.length} 个文件变更，请审查`
    });
  }
}, 60000);  // 每分钟检查一次
```

#### 场景3: 协作工作流
```javascript
// 父会话
const analyzer = await sessions_spawn({
  task: "分析项目结构",
  label: "analyzer",
  mode: "session"
});

const reviewer = await sessions_spawn({
  task: "审查代码质量",
  label: "reviewer",
  mode: "session"
});

// 分析完成后，将结果发送给审查者
analyzer.then(async (result) => {
  await sessions_send({
    label: "reviewer",
    message: `分析结果已就绪，请基于以下结构进行审查：\n${JSON.stringify(result)}`
  });
});
```

## subagents 工具（管理子会话）

### 列出子会话
```javascript
// 父会话查看所有子会话
const agents = await subagents({ action: "list" });

// 输出示例
[
  {
    sessionKey: "subagent-xxx",
    label: "code-reviewer",
    status: "running",
    startTime: 1704931200000,
    task: "审查 API 路由"
  },
  {
    sessionKey: "subagent-yyy",
    label: "doc-generator",
    status: "completed",
    startTime: 1704931500000,
    endTime: 1704932000000,
    task: "生成文档"
  }
]
```

### 筛选子会话
```javascript
// 只显示最近 N 分钟内创建的
const recent = await subagents({
  action: "list",
  recentMinutes: 60
});

// 父会话可以筛选特定的子会话
const runningAgents = agents.filter(agent => agent.status === "running");
```

### 引导子会话（Steer）
```javascript
// 父会话引导子会话的行为
await subagents({
  action: "steer",
  target: "subagent-xxx",
  message: "请专注于性能优化，忽略命名规范问题"
});
```

### 终止子会话
```javascript
// 父会话终止子会话
await subagents({
  action: "kill",
  target: "subagent-xxx"
});
```

## 会话历史

### 获取子会话历史
```javascript
// 父会话获取子会话的消息历史
const history = await sessions_history({
  sessionKey: "subagent-xxx",
  limit: 50,
  includeTools: true
});

// 输出示例
[
  {
    role: "user",
    content: "开始代码审查",
    timestamp: 1704931200000
  },
  {
    role: "assistant",
    content: "正在分析...",
    toolCalls: [
      { name: "read", path: "src/api.ts" }
    ],
    timestamp: 1704931250000
  }
]
```

### 用于调试
```javascript
// 父会话可以查看子会话的执行过程
const history = await sessions_history({
  sessionKey: "subagent-xxx",
  includeTools: true
});

// 分析子会话使用了哪些工具
const toolsUsed = history
  .filter(msg => msg.toolCalls)
  .flatMap(msg => msg.toolCalls)
  .map(call => call.name);

console.log("子会话使用的工具:", toolsUsed);
```

## 完整通信流程示例

### 示例1: 代码审查工作流

#### 步骤1: 父会话创建子会话
```javascript
// 父会话
const reviewer = await sessions_spawn({
  task: `
    执行代码审查：
    1. 读取 /home/user/project/src/api/users.ts
    2. 检查安全漏洞和性能问题
    3. 返回 JSON 格式的报告
  `,
  label: "code-reviewer",
  runtime: "subagent",
  mode: "run"
});
```

#### 步骤2: 子会话执行任务
```javascript
// 子会话内部
// 1. 读取文件
const code = await read({ path: "src/api/users.ts" });

// 2. 分析代码
const issues = analyzeCode(code);

// 3. 返回结果
return {
  success: true,
  file: "src/api/users.ts",
  issues: [
    { type: "SQL注入", severity: "high", line: 45, description: "..." },
    { type: "未验证输入", severity: "medium", line: 78, description: "..." }
  ],
  recommendations: [
    "使用参数化查询",
    "添加输入验证"
  ]
};
```

#### 步骤3: 父会话接收结果
```javascript
// 父会话
console.log("审查结果:", reviewer.result);

// 生成报告
const report = generateReport(reviewer.result);
await write({
  path: "/home/user/project/docs/code-review.md",
  content: report
});
```

### 示例2: 协作文档生成

#### 步骤1: 父会话创建多个子会话
```javascript
// 父会话
const apiDoc = await sessions_spawn({
  task: "生成 API 文档",
  label: "api-doc",
  mode: "session"
});

const userGuide = await sessions_spawn({
  task: "生成用户指南",
  label: "user-guide",
  mode: "session"
});

const architectureDoc = await sessions_spawn({
  task: "生成架构文档",
  label: "architecture-doc",
  mode: "session"
});
```

#### 步骤2: 父会话发送参数
```javascript
// 父会话
await sessions_send({
  label: "api-doc",
  message: `
    基于 src/api/ 目录生成文档
    输出格式：Markdown
    包含：端点、参数、响应示例
  `
});

await sessions_send({
  label: "user-guide",
  message: `
    基于 README.md 生成用户指南
    目标受众：开发人员
    输出格式：Markdown
  `
});
```

#### 步骤3: 子会话返回结果
```javascript
// 子会话（api-doc）
const apiRoutes = await analyzeApiRoutes();
const doc = generateApiDoc(apiRoutes);

// 返回结果
return {
  success: true,
  document: doc,
  format: "markdown",
  fileCount: 12
};
```

#### 步骤4: 父会话协调和汇总
```javascript
// 父会话等待所有子会话完成
const [apiResult, guideResult, archResult] = await Promise.all([
  waitForCompletion("api-doc"),
  waitForCompletion("user-guide"),
  waitForCompletion("architecture-doc")
]);

// 汇总结果
const summary = `
# 项目文档索引

## API 文档
${apiResult.document.substring(0, 200)}...

## 用户指南
${guideResult.document.substring(0, 200)}...

## 架构文档
${archResult.document.substring(0, 200)}...
`;

await write({
  path: "/home/user/project/docs/INDEX.md",
  content: summary
});
```

### 示例3: 动态调整任务

#### 步骤1: 父会话创建子会话
```javascript
// 父会话
const worker = await sessions_spawn({
  task: "分析项目所有文件的代码质量",
  label: "code-analyzer",
  mode: "session"
});
```

#### 步骤2: 父会话发现只需要分析特定文件
```javascript
// 父会话
const criticalFiles = [
  "src/auth.ts",
  "src/api/payments.ts",
  "src/db/queries.ts"
];

await sessions_send({
  label: "code-analyzer",
  message: `
    任务更新：只分析以下关键文件：
    ${criticalFiles.join('\n    ')}

    重点关注：
    - 安全漏洞
    - 数据库查询优化
    - 错误处理
  `
});
```

#### 步骤3: 子会话调整工作
```javascript
// 子会话接收新消息
// 根据新消息调整任务范围

// 只分析指定的文件
for (const file of criticalFiles) {
  const code = await read({ path: file });
  const issues = analyzeCode(code);
  results.push({ file, issues });
}

return results;
```

## 通信模式总结

### 单向通信（父 → 子）
```javascript
// 任务分配
await sessions_spawn({ task: "..." });

// 参数传递
await sessions_send({ sessionKey: "...", message: "..." });
```

### 单向通信（子 → 父）
```javascript
// 结果返回（mode: "run"）
const result = await sessions_spawn({ task: "..." });

// 进度报告（通过 sessions_send）
// 子会话主动推送进度
```

### 双向通信
```javascript
// 持续的会话（mode: "session"）
const child = await sessions_spawn({ task: "...", mode: "session" });

// 父会话发送新指令
await sessions_send({ sessionKey: "...", message: "..." });

// 子会话返回结果
// 通过 sessions_send 或直接返回
```

### 广播通信（父 → 多子）
```javascript
// 父会话向多个子会话发送消息
const agents = ["agent-1", "agent-2", "agent-3"];

await Promise.all(
  agents.map(agentKey =>
    sessions_send({
      sessionKey: agentKey,
      message: "所有任务暂停，等待新指令"
    })
  )
);
```

## 实践要点

### 1. 明确通信协议
```javascript
// 父会话定义通信格式
{
  task: `
    返回结果格式：
    {
      "status": "success" | "error",
      "data": { ... },
      "message": string
    }
  `
}
```

### 2. 错误处理
```javascript
// 子会话捕获错误并返回
try {
  const result = await doTask();
  return { success: true, data: result };
} catch (error) {
  return {
    success: false,
    error: error.message,
    stack: error.stack
  };
}
```

### 3. 超时处理
```javascript
// 父会话设置超时
const timeout = 30000;  // 30秒

const child = await Promise.race([
  sessions_spawn({ task: "...", timeoutSeconds: 30 }),
  new Promise((_, reject) =>
    setTimeout(() => reject(new Error("Timeout")), timeout)
  )
]);
```

### 4. 资源清理
```javascript
// 父会话确保子会话被正确清理
try {
  const result = await sessions_spawn({
    task: "...",
    mode: "run",
    cleanup: "delete"
  });
  return result;
} finally {
  // 确保子会话被删除
  await subagents({ action: "kill", target: sessionKey });
}
```

## 学习路径

### 初学者
1. 理解父子会话的基本关系
2. 掌握 sessions_spawn 的基础用法
3. 学会接收子会话的返回结果

### 进阶用户
1. 使用 sessions_send 进行动态通信
2. 通过 subagents 管理子会话
3. 实现复杂的协作工作流

### 高级用户
1. 优化通信性能
2. 实现自动化流水线
3. 构建分布式任务系统

## 参考资源

### 官方文档
- sessions_spawn: https://docs.openclaw.ai/tools/sessions_spawn
- sessions_send: https://docs.openclaw.ai/tools/sessions_send
- sessions_history: https://docs.openclaw.ai/tools/sessions_history
- subagents: https://docs.openclaw.ai/tools/subagents

## 总结

父子会话通信机制核心要点：

1. **父子关系**: 主会话可以创建子会话
2. **双向通信**: 父→子（任务分配），子→父（结果返回）
3. **创建方式**: sessions_spawn 创建子会话
4. **参数传递**: task、attachments、cwd、model 等
5. **返回机制**: mode="run" 自动返回，mode="session" 持续通信
6. **动态通信**: sessions_send 实时发送消息
7. **会话管理**: subagents 列出、引导、终止子会话
8. **历史追踪**: sessions_history 查看执行过程

关键实践：
- 清晰定义通信协议和返回格式
- 子会话应返回结构化的结果
- 使用 label 便于引用子会话
- 设置合理的超时时间
- 适当清理完成的子会话
- 通过历史记录进行调试

下一步：学习跨会话消息传递机制
