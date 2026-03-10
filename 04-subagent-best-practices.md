# OpenClaw 学习笔记 - 第4讲：subagent 使用规范

## 学习时间
- 2026-03-10 20:55

## 核心概念

### subagent 角色定位
subagent 是主会话的辅助智能体，用于执行特定任务。它应该专注于完成分配的任务，而不是越界或自行决策。

### 核心原则
1. **专注单一任务**: 每个 subagent 有明确的单一目标
2. **权限边界**: subagent 只能访问任务所需的资源
3. **结果导向**: subagent 应返回清晰、结构化的结果
4. **可追溯**: subagent 的行为应该可记录和审计

## 创建 subagent 的规范

### 1. 任务描述规范

#### ✅ 好的任务描述
```javascript
// 清晰、具体、可验证
{
  task: "审查 /home/user/project/src/api.ts 文件，检查以下方面：\n" +
        "1. SQL 注入漏洞\n" +
        "2. 认证和授权问题\n" +
        "3. 错误处理是否充分\n" +
        "返回格式：JSON，包含文件路径、问题列表、严重程度、建议修复方案"
}
```

#### ❌ 不好的任务描述
```javascript
// 模糊、宽泛、无验证标准
{
  task: "检查代码安全性"  // 太宽泛
}
{
  task: "看看这个项目有没有问题"  // 太随意
}
{
  task: "把项目搞好"  // 不明确
}
```

### 2. 输出格式规范

#### 标准化输出
```javascript
// 在任务中指定输出格式
{
  task: "分析项目依赖，返回以下 JSON 格式：\n" +
        "{\n" +
        "  \"packageName\": string,\n" +
        "  \"version\": string,\n" +
        "  \" vulnerabilities\": {\n" +
        "    \"critical\": number,\n" +
        "    \"high\": number,\n" +
        "    \"medium\": number,\n" +
        "    \"low\": number\n" +
        "  },\n" +
        "  \"recommendation\": string\n" +
        "}"
}
```

#### Markdown 输出
```javascript
{
  task: "生成 API 文档，使用 Markdown 格式：\n" +
        "# API 文档\n\n" +
        "## 端点\n\n" +
        "### GET /api/users\n" +
        "- 描述：...\n" +
        "- 参数：...\n" +
        "- 响应：..."
}
```

### 3. 上下文传递规范

#### 通过参数传递
```javascript
// 传递必要参数
{
  task: "分析代码复杂度",
  attachments: [
    {
      name: "main.ts",
      content: fs.readFileSync('/path/to/main.ts', 'utf8'),
      encoding: 'utf8'
    }
  ],
  cwd: "/home/user/project"
}
```

#### 避免过度传递
```javascript
// ✅ 好：只传递相关文件
{
  task: "审查认证逻辑",
  attachments: [
    { name: "auth.ts", content: "..." }
  ]
}

// ❌ 差：传递整个项目
{
  task: "审查认证逻辑",
  attachments: allProjectFiles  // 太多，浪费资源
}
```

### 4. 超时控制规范

#### 根据任务复杂度设置超时
```javascript
// 简单任务：较短超时
{
  task: "读取 config.json 并验证格式",
  timeoutSeconds: 30
}

// 中等任务：中等超时
{
  task: "审查单个文件的代码质量",
  timeoutSeconds: 120
}

// 复杂任务：较长超时
{
  task: "分析整个项目的架构",
  timeoutSeconds: 600
}

// 长时间任务：明确说明
{
  task: "执行完整的代码审查，可能需要 10-15 分钟",
  timeoutSeconds: 1800,
  runTimeoutSeconds: 1800
}
```

## subagent 行为规范

### 1. 专注原则

#### ✅ 应该做的
```javascript
// 专注于任务
// 只访问必要的文件
// 只使用必要的工具
// 返回任务要求的结果
```

#### ❌ 不应该做的
```javascript
// 随意探索无关文件
// 执行任务外的操作
// 修改任务范围外的代码
// 自行决策重要的架构变更
```

### 2. 沟通规范

#### 内部日志（给自己看）
```javascript
// 输出详细的执行日志
console.log("开始分析文件...");
console.log("发现 3 个潜在问题...");
console.log("生成报告中...");
```

#### 外部输出（给主会话看）
```javascript
// 返回清晰、简洁的结果
return {
  summary: "发现 3 个安全问题",
  issues: [
    { type: "SQL注入", severity: "high", line: 45 },
    { type: "未验证输入", severity: "medium", line: 78 },
    { type: "敏感信息泄露", severity: "critical", line: 120 }
  ],
  recommendation: "建议立即修复 SQL 注入和敏感信息泄露问题"
};
```

### 3. 错误处理规范

#### ✅ 优雅的错误处理
```javascript
try {
  const result = await performTask();
  return result;
} catch (error) {
  // 返回结构化错误信息
  return {
    success: false,
    error: error.message,
    stack: error.stack,
    timestamp: new Date().toISOString()
  };
}
```

#### ❌ 不好的错误处理
```javascript
// 直接崩溃
throw error;

// 忽略错误
// 继续执行，导致更多问题

// 返回模糊信息
return "出错了";  // 没有有用信息
```

## 常见场景规范

### 场景1: 代码审查

#### 任务定义
```javascript
{
  task: "执行代码审查，重点检查：\n" +
        "1. 安全漏洞（SQL注入、XSS、CSRF等）\n" +
        "2. 性能问题（N+1查询、不必要的计算）\n" +
        "3. 代码质量（重复代码、命名规范）\n" +
        "4. 错误处理（异常捕获、错误消息）\n\n" +
        "返回格式：Markdown，包含：\n" +
        "- 执行摘要\n" +
        "- 问题列表（按严重程度排序）\n" +
        "- 每个问题的详细说明\n" +
        "- 修复建议和代码示例",
  cwd: "/home/user/project",
  mode: "run",
  cleanup: "delete"
}
```

#### 输出示例
```markdown
# 代码审查报告

## 执行摘要
审查了 15 个文件，共 2345 行代码。发现 7 个问题：
- 严重：2 个
- 高：3 个
- 中：2 个

## 问题列表

### 1. SQL 注入漏洞（严重）
**位置**: `src/api/users.ts:45`

**问题描述**:
```typescript
const query = `SELECT * FROM users WHERE id = ${userId}`;
```
直接拼接用户输入到 SQL 查询，存在 SQL 注入风险。

**修复建议**:
```typescript
import { pool } from './db';
const query = 'SELECT * FROM users WHERE id = $1';
const result = await pool.query(query, [userId]);
```

### 2. 敏感信息泄露（严重）
**位置**: `src/config/index.ts:23`

**问题描述**:
日志中输出完整的 API 密钥：
```typescript
console.log('API Key:', process.env.API_KEY);
```

**修复建议**:
使用环境变量管理，并避免在日志中输出敏感信息：
```typescript
// 只输出部分信息
console.log('API Key:', process.env.API_KEY?.substring(0, 8) + '...');
```

...
```

### 场景2: 文档生成

#### 任务定义
```javascript
{
  task: "生成 API 文档，基于以下规范：\n" +
        "1. 分析 src/api/ 目录下的所有路由文件\n" +
        "2. 提取端点、参数、响应格式\n" +
        "3. 生成清晰的 Markdown 文档\n\n" +
        "文档结构：\n" +
        "# API 文档\n\n" +
        "## 概述\n\n" +
        "## 认证\n\n" +
        "## 端点\n\n" +
        "### [方法] /path\n" +
        "- 描述\n" +
        "- 请求头\n" +
        "- 路径参数\n" +
        "- 查询参数\n" +
        "- 请求体\n" +
        "- 响应\n\n" +
        "## 错误码\n\n" +
        "## 速率限制",
  cwd: "/home/user/project",
  mode: "run"
}
```

### 场景3: 依赖分析

#### 任务定义
```javascript
{
  task: "分析项目依赖，检查：\n" +
        "1. 是否有已废弃的包\n" +
        "2. 是否有已知的安全漏洞\n" +
        "3. 是否有重复或未使用的依赖\n" +
        "4. 版本冲突\n\n" +
        "返回 JSON 格式：\n" +
        "{\n" +
        "  \"dependencies\": {\n" +
        "    \"total\": number,\n" +
        "    \"direct\": number,\n" +
        "    \"deprecated\": number,\n" +
        "    \"vulnerable\": number\n" +
        "  },\n" +
        "  \"issues\": [\n" +
        "    {\n" +
        "      \"package\": string,\n" +
        "      \"version\": string,\n" +
        "      \"type\": \"deprecated\"|\"vulnerable\"|\"unused\"|\"conflict\",\n" +
        "      \"severity\": \"critical\"|\"high\"|\"medium\"|\"low\",\n" +
        "      \"description\": string,\n" +
        "      \"recommendation\": string\n" +
        "    }\n" +
        "  ],\n" +
        "  \"recommendations\": string[]\n" +
        "}",
  cwd: "/home/user/project",
  mode: "run"
}
```

## 命名规范

### session 标签命名
```javascript
// ✅ 好的命名
{
  label: "code-review-api-auth"  // 清晰、描述性
}
{
  label: "doc-gen-v1.2"  // 包含版本信息
}
{
  label: "dependency-audit-20260310"  // 包含日期
}

// ❌ 不好的命名
{
  label: "agent-1"  // 太通用
}
{
  label: "test"  // 不明确
}
{
  label: "abcxyz"  // 无意义
}
```

## 资源管理

### 1. 并发控制
```javascript
// ✅ 好：控制并发数量
const MAX_CONCURRENT = 3;

// 批量处理，限制并发
for (let i = 0; i < tasks.length; i += MAX_CONCURRENT) {
  const batch = tasks.slice(i, i + MAX_CONCURRENT);
  await Promise.all(batch.map(task => createSubagent(task)));
}

// ❌ 差：无限制并发
await Promise.all(tasks.map(task => createSubagent(task)));
```

### 2. 清理策略
```javascript
// 一次性任务：自动清理
{
  mode: "run",
  cleanup: "delete"  // 任务完成后删除
}

// 需要审计：保留会话
{
  mode: "run",
  cleanup: "keep"  // 保留以便后续检查
}

// 持久会话：手动管理
{
  mode: "session",
  cleanup: "keep"  // 必须手动清理
}
```

### 3. 内存管理
```javascript
// ✅ 好：传递必要的数据
{
  task: "分析代码",
  attachments: [
    { name: "code.js", content: relevantCodeOnly }
  ]
}

// ❌ 差：传递大文件
{
  task: "分析单个函数",
  attachments: [
    { name: "project.zip", content: entireProject }  // 太大
  ]
}
```

## 监控和调试

### 1. 状态监控
```javascript
// 定期检查 subagent 状态
const agents = await subagents({ action: "list", recentMinutes: 60 });

// 检查长时间运行的 agent
const runningTooLong = agents.filter(agent =>
  agent.startTime < Date.now() - 3600000  // 超过1小时
);

if (runningTooLong.length > 0) {
  console.log("警告：以下 agent 运行时间过长:", runningTooLong);
}
```

### 2. 日志输出
```javascript
// subagent 内部
console.log("[INFO] 开始处理文件...");
console.log("[DEBUG] 解析配置...");
console.log("[WARN] 发现潜在问题...");
console.log("[ERROR] 处理失败:", error);

// 主会话可以访问这些日志
const logs = await getAgentLogs(sessionKey);
console.log("Agent 日志:", logs);
```

### 3. 手动干预
```javascript
// 引导正在运行的 agent
await subagents({
  action: "steer",
  target: sessionKey,
  message: "请专注于性能问题，忽略命名规范问题"
});

// 终止卡住的 agent
await subagents({
  action: "kill",
  target: sessionKey
});
```

## 安全考虑

### 1. 权限隔离
```javascript
// 限制 subagent 的访问范围
{
  cwd: "/home/user/project",  // 限制工作目录
  sandbox: "require"  // 要求沙箱环境
}
```

### 2. 输入验证
```javascript
// 在任务中明确输入格式
{
  task: "分析用户输入，验证：\n" +
        "- 输入必须是有效的 JSON\n" +
        "- 必须包含 'name' 和 'email' 字段\n" +
        "- email 必须符合 RFC 5322 格式\n\n" +
        "如果输入无效，返回错误信息"
}
```

### 3. 输出过滤
```javascript
// 避免输出敏感信息
{
  task: "生成配置文件报告\n" +
        "⚠️ 不要输出：\n" +
        "- API 密钥\n" +
        "- 密码\n" +
        "- 令牌\n" +
        "- 私钥\n\n" +
        "用 '***' 替换敏感信息"
}
```

## 性能优化

### 1. 任务分解
```javascript
// ✅ 好：分解大任务
const tasks = [
  { task: "分析模块 A 的依赖" },
  { task: "分析模块 B 的依赖" },
  { task: "分析模块 C 的依赖" }
];
const results = await Promise.all(tasks.map(createSubagent));

// ❌ 差：一个 agent 做所有事
const result = await createSubagent({
  task: "分析所有模块的依赖"
});
```

### 2. 缓存策略
```javascript
// 使用文件缓存避免重复计算
{
  task: "分析代码复杂度\n" +
        "先检查 cache/complexity.json\n" +
        "如果存在且文件未修改，使用缓存\n" +
        "否则重新计算并更新缓存"
}
```

### 3. 增量处理
```javascript
// 只处理变更的文件
{
  task: "重新审查代码\n" +
        "1. 获取 git status 找出变更的文件\n" +
        "2. 只审查这些文件\n" +
        "3. 返回变更的影响分析"
}
```

## 测试和验证

### 1. 单元测试
```javascript
// 测试 subagent 的输入输出
describe('code-review agent', () => {
  it('should return structured JSON', async () => {
    const result = await sessions_spawn({
      task: "分析这段代码并返回 JSON",
      attachments: [{ name: "test.js", content: "..." }]
    });

    expect(result).toHaveProperty('issues');
    expect(Array.isArray(result.issues)).toBe(true);
  });
});
```

### 2. 集成测试
```javascript
// 测试整个工作流
describe('multi-agent workflow', () => {
  it('should coordinate multiple agents', async () => {
    const agent1 = await sessions_spawn({ task: "..." });
    const agent2 = await sessions_spawn({ task: "..." });

    const results = await Promise.all([agent1, agent2]);

    expect(results).toHaveLength(2);
    expect(results[0]).toBeDefined();
    expect(results[1]).toBeDefined();
  });
});
```

## 学习路径

### 初学者
1. 理解 subagent 的角色和边界
2. 学会定义清晰的任务描述
3. 掌握基本的输入输出格式

### 进阶用户
1. 实现复杂的工作流
2. 优化性能和资源使用
3. 实现监控和调试

### 高级用户
1. 构建自动化的 CI/CD 流水线
2. 实现 subagent 之间的协作
3. 贡献新的模式和最佳实践

## 参考资源

### 官方文档
- sessions_spawn: https://docs.openclaw.ai/tools/sessions_spawn
- subagents: https://docs.openclaw.ai/tools/subagents
- 最佳实践：https://docs.openclaw.ai/concepts/best-practices

### 相关技能
- coding-agent: 编码任务委托
- gh-issues: GitHub Issues 自动化

## 总结

subagent 使用规范核心要点：

1. **专注单一任务**: 每个 subagent 有明确的单一目标
2. **清晰的描述**: 任务描述要具体、可验证
3. **标准输出**: 指定明确的输出格式（JSON、Markdown）
4. **权限边界**: 只访问任务所需的资源
5. **优雅处理**: 良好的错误处理和日志记录
6. **资源管理**: 控制并发，合理设置超时
7. **安全考虑**: 隔离权限，过滤敏感信息
8. **可追踪**: 记录行为，便于审计

关键实践：
- 任务描述要具体、可验证
- 输出格式要标准化（JSON/Markdown）
- 避免传递不必要的数据
- 控制并发数量
- 监控 agent 状态
- 保留关键会话用于审计

下一步：学习父子会话通信机制
