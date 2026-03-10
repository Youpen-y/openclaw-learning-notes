# OpenClaw 学习笔记 - 第8讲：ACP集成和Codex

## 学习时间
- 2026-03-10 21:50

## 核心概念

### 什么是 ACP
ACP (Agent Coding Protocol) 是 OpenClaw 的编码协议，集成了多个专业的编码助手，用于处理代码相关的任务。

### 支持的编码助手

#### 1. Codex
- **提供者**: OpenAI
- **特点**: 强大的代码生成和理解能力
- **适用场景**: 复杂的代码生成、算法实现、代码优化

#### 2. Claude Code
- **提供者**: Anthropic
- **特点**: 良好的代码理解和解释能力
- **适用场景**: 代码审查、重构、文档生成

#### 3. Pi
- **提供者**: Inflection AI
- **特点**: 友好的交互式编码体验
- **适用场景**: 教学场景、代码解释

### ACP vs Subagent

| 特性 | ACP | Subagent |
|------|-----|----------|
| 专用性 | 编码专用 | 通用任务 |
| 工具集成 | 深度集成编辑器 | 标准工具集 |
| 编辑器支持 | VSCode, Vim等 | 无 |
| 适用场景 | 编码任务 | 任意任务 |
| 配置 | 需要 agentId | 使用默认模型 |
| 成本 | 通常更高 | 较低 |

## sessions_spawn 与 ACP

### 基本用法

#### 指定 runtime 为 "acp"
```javascript
const codingSession = await sessions_spawn({
  task: "实现一个二叉树遍历算法",
  runtime: "acp",      // 使用 ACP 运行时
  agentId: "codex",    // 指定使用 Codex
  mode: "session",
  cwd: "/home/user/project"
});
```

### agentId 参数

#### Codex
```javascript
await sessions_spawn({
  task: "实现快速排序算法",
  runtime: "acp",
  agentId: "codex",  // 使用 Codex
  mode: "session"
});
```

#### Claude Code
```javascript
await sessions_spawn({
  task: "审查代码并提出重构建议",
  runtime: "acp",
  agentId: "claude-code",  // 使用 Claude Code
  mode: "session"
});
```

#### Pi
```javascript
await sessions_spawn({
  task: "解释这段代码的工作原理",
  runtime: "acp",
  agentId: "pi",  // 使用 Pi
  mode: "session"
});
```

## 线程绑定模式

### Discord 线程集成

```javascript
// 在 Discord 中创建绑定的编码会话
await sessions_spawn({
  task: "为项目添加用户认证功能",
  runtime: "acp",
  agentId: "claude-code",
  mode: "session",
  thread: true,  // 绑定到 Discord 线程
  cwd: "/home/user/project"
});

// 这会在 Discord 中创建一个新线程
// 所有的编码交互都在该线程中进行
```

### 优点
- **可见性**: 编码过程对用户可见
- **实时反馈**: 用户可以实时查看进度
- **互动性**: 用户可以随时参与讨论
- **历史记录**: 完整的编码历史

## ACP 适用场景

### 场景1: 代码生成

#### 生成新功能
```javascript
await sessions_spawn({
  task: `
    为 Express 应用添加以下功能：

    1. 用户注册端点 POST /api/users/register
    2. 用户登录端点 POST /api/users/login
    3. JWT 认证中间件
    4. 密码加密和验证

    要求：
    - 使用 TypeScript
    - 输入验证
    - 错误处理
    - 遵循 RESTful 规范
  `,
  runtime: "acp",
  agentId: "codex",
  mode: "session",
  cwd: "/home/user/project"
});
```

#### 生成算法实现
```javascript
await sessions_spawn({
  task: `
    实现以下算法：

    1. 深度优先搜索 (DFS)
    2. 广度优先搜索 (BFS)
    3. Dijkstra 最短路径

    要求：
    - 使用 TypeScript
    - 添加类型定义
    - 包含单元测试
    - 添加文档注释
  `,
  runtime: "acp",
  agentId: "codex",
  mode: "session"
});
```

### 场景2: 代码审查

#### 安全审查
```javascript
await sessions_spawn({
  task: `
    审查以下代码的安全性：

    1. 检查 SQL 注入漏洞
    2. 检查 XSS 漏洞
    3. 检查 CSRF 保护
    4. 检查敏感信息泄露
    5. 检查输入验证

    项目路径: /home/user/project/src

    输出：
    - 详细的问题报告
    - 每个问题的修复建议
    - 修复后的代码示例
  `,
  runtime: "acp",
  agentId: "claude-code",
  mode: "run"
});
```

#### 性能审查
```javascript
await sessions_spawn({
  task: `
    审查代码性能：

    1. 识别 N+1 查询
    2. 检查不必要的计算
    3. 分析时间复杂度
    4. 检查内存泄漏风险

    重点文件：
    - src/api/routes.ts
    - src/db/queries.ts

    输出优化建议和代码
  `,
  runtime: "acp",
  agentId: "claude-code",
  mode: "run"
});
```

### 场景3: 代码重构

#### 重构旧代码
```javascript
await sessions_spawn({
  task: `
    重构以下代码：

    文件: src/legacy/utils.ts

    目标：
    1. 提高可读性
    2. 添加类型注解
    3. 拆分复杂函数
    4. 使用现代 JavaScript 特性
    5. 添加单元测试

    保持功能不变，只优化结构
  `,
  runtime: "acp",
  agentId: "codex",
  mode: "session"
});
```

#### 架构优化
```javascript
await sessions_spawn({
  task: `
    优化项目架构：

    当前问题：
    - 代码耦合严重
    - 缺乏清晰的模块划分
    - 难以测试

    目标架构：
    - 分层架构 (Controller -> Service -> Repository)
    - 依赖注入
    - 清晰的模块边界

    请重构代码并说明改动
  `,
  runtime: "acp",
  agentId: "claude-code",
  mode: "session"
});
```

### 场景4: Bug 修复

#### 修复已知 Bug
```javascript
await sessions_spawn({
  task: `
    修复以下 Bug：

    Bug 描述：
    用户报告登录后立即被登出

    相关文件：
    - src/auth/middleware.ts
    - src/auth/jwt.ts

    步骤：
    1. 阅读相关代码
    2. 识别问题
    3. 修复 Bug
    4. 添加回归测试
  `,
  runtime: "acp",
  agentId: "codex",
  mode: "session"
});
```

#### 调试问题
```javascript
await sessions_spawn({
  task: `
    调试以下问题：

    错误信息：
    "TypeError: Cannot read property 'id' of undefined"

    堆栈：
    at UserService.getUser (/home/user/project/src/services/UserService.ts:45)

    请：
    1. 分析错误原因
    2. 提供修复方案
    3. 添加防御性编程
  `,
  runtime: "acp",
  agentId: "claude-code",
  mode: "session"
});
```

### 场景5: 测试生成

#### 单元测试
```javascript
await sessions_spawn({
  task: `
    为以下代码生成单元测试：

    文件: src/services/UserService.ts

    要求：
    - 使用 Jest
    - 覆盖所有函数
    - 包括边界情况
    - 使用 Mock 外部依赖
    - 代码覆盖率 > 80%
  `,
  runtime: "acp",
  agentId: "codex",
  mode: "run"
});
```

#### 集成测试
```javascript
await sessions_spawn({
  task: `
    生成 API 集成测试：

    端点：
    - POST /api/users
    - GET /api/users/:id
    - PUT /api/users/:id
    - DELETE /api/users/:id

    要求：
    - 使用 Supertest
    - 测试正常流程
    - 测试错误情况
    - 使用测试数据库
  `,
  runtime: "acp",
  agentId: "codex",
  mode: "run"
});
```

## 与其他工具集成

### 与 coding-agent 技能

#### 区别
- **coding-agent 技能**: 在 OpenClaw 框架内处理编码任务
- **ACP (Codex)**: 集成专业的编码助手，有编辑器支持

#### 何时使用哪个
```javascript
// ✅ 使用 coding-agent 技能
// 简单的文件编辑
await edit({ path: "file.js", oldText: "...", newText: "..." });

// 一次性快速修复
await codingAgent({ task: "修复这个 bug", mode: "run" });

// ✅ 使用 ACP (Codex)
// 复杂的功能实现
await sessions_spawn({
  task: "实现完整的认证系统",
  runtime: "acp",
  agentId: "codex",
  mode: "session"
});

// 需要深度代码理解
await sessions_spawn({
  task: "审查整个代码库",
  runtime: "acp",
  agentId: "claude-code",
  mode: "session"
});
```

### 与 Git 集成

#### 创建 PR
```javascript
await sessions_spawn({
  task: `
    创建 Pull Request：

    1. 创建新分支 feature/add-auth
    2. 推送更改
    3. 创建 PR
    4. 编写 PR 描述

    变更：
    - 添加用户认证功能
    - 更新文档

    目标分支: main
  `,
  runtime: "acp",
  agentId: "codex",
  mode: "session",
  cwd: "/home/user/project"
});
```

#### 处理 Review 评论
```javascript
await sessions_spawn({
  task: `
    处理 PR 评论：

    PR #123

    评论：
    1. "请添加类型定义"
    2. "重构这个函数"
    3. "添加测试"

    请：
    1. 阅读所有评论
    2. 逐一处理
    3. 推送更新
    4. 回复评论
  `,
  runtime: "acp",
  agentId: "codex",
  mode: "session"
});
```

## 工作目录管理

### cwd 参数

```javascript
// 设置工作目录
await sessions_spawn({
  task: "实现新功能",
  runtime: "acp",
  agentId: "codex",
  cwd: "/home/user/project",  // 工作目录
  mode: "session"
});
```

### 目录结构感知

```javascript
// ACP 会感知目录结构
const project = {
  cwd: "/home/user/project",
  // ACP 可以访问：
  // - src/
  // - tests/
  // - docs/
  // - package.json
  // - tsconfig.json
};
```

## 模型选择

### Codex 特点
- ✅ 强大的代码生成
- ✅ 良好的算法实现
- ✅ 复杂任务的推理
- ❌ 成本较高

### Claude Code 特点
- ✅ 良好的代码理解
- ✅ 清晰的解释
- ✅ 安全审查
- ❌ 生成速度较慢

### Pi 特点
- ✅ 友好的交互
- ✅ 教学导向
- ✅ 代码解释
- ❌ 代码生成能力较弱

### 选择建议
```javascript
// 代码生成 → Codex
await sessions_spawn({
  runtime: "acp",
  agentId: "codex",
  task: "实现快速排序"
});

// 代码审查 → Claude Code
await sessions_spawn({
  runtime: "acp",
  agentId: "claude-code",
  task: "审查代码安全性"
});

// 代码教学 → Pi
await sessions_spawn({
  runtime: "acp",
  agentId: "pi",
  task: "解释这段代码"
});
```

## 实践要点

### 1. 清晰的任务描述
```javascript
// ✅ 好：详细的任务描述
await sessions_spawn({
  task: `
    实现用户认证功能：

    功能要求：
    - 用户注册：POST /api/auth/register
    - 用户登录：POST /api/auth/login
    - JWT 验证：中间件保护路由
    - 密码加密：使用 bcrypt

    技术要求：
    - 使用 TypeScript
    - 输入验证：使用 Zod
    - 错误处理：标准错误响应
    - 日志记录：使用 Winston

    测试要求：
    - 单元测试：覆盖率 > 80%
    - 集成测试：测试所有端点

    文档要求：
    - API 文档：OpenAPI 格式
    - 使用示例：README.md
  `,
  runtime: "acp",
  agentId: "codex"
});

// ❌ 差：模糊的任务描述
await sessions_spawn({
  task: "实现认证",
  runtime: "acp",
  agentId: "codex"
});
```

### 2. 上下文提供
```javascript
// ✅ 好：提供足够的上下文
await sessions_spawn({
  task: "在现有代码基础上添加功能",
  runtime: "acp",
  agentId: "codex",
  cwd: "/home/user/project",
  attachments: [
    { name: "README.md", content: readmeContent },
    { name: "package.json", content: packageJson }
  ]
});

// ❌ 差：没有上下文
await sessions_spawn({
  task: "添加功能",
  runtime: "acp",
  agentId: "codex"
});
```

### 3. 模式选择
```javascript
// ✅ 好：根据任务选择模式
// 一次性任务 → run
await sessions_spawn({
  task: "生成单元测试",
  runtime: "acp",
  agentId: "codex",
  mode: "run"
});

// 迭代任务 → session
await sessions_spawn({
  task: "实现完整的功能",
  runtime: "acp",
  agentId: "codex",
  mode: "session"
});

// ❌ 差：模式选择不当
// 长时间任务用 run
await sessions_spawn({
  task: "实现整个系统",
  runtime: "acp",
  agentId: "codex",
  mode: "run"  // 可能超时
});
```

### 4. 超时设置
```javascript
// ✅ 好：设置合理的超时
await sessions_spawn({
  task: "审查代码",
  runtime: "acp",
  agentId: "claude-code",
  mode: "run",
  timeoutSeconds: 300  // 5分钟
});

// ❌ 差：没有超时或超时太短
await sessions_spawn({
  task: "实现复杂功能",
  runtime: "acp",
  agentId: "codex",
  mode: "run",
  timeoutSeconds: 30  // 太短
});
```

## 常见问题

### 问题1: ACP 会话不响应

```javascript
// 解决方案：检查 agentId 配置
// 确保使用正确的 agentId
const agentIds = ["codex", "claude-code", "pi"];

// 检查配置
const config = await getACPConfig();
console.log("可用的 agents:", config.availableAgents);
```

### 问题2: 代码质量不佳

```javascript
// 解决方案：提供详细的要求和示例
await sessions_spawn({
  task: `
    实现功能，要求：

    1. 代码风格：遵循项目现有的代码风格
    2. 错误处理：所有异步操作都要有错误处理
    3. 类型定义：使用 TypeScript 类型
    4. 测试：包含单元测试

    参考代码：
    ${referenceCode}
  `,
  runtime: "acp",
  agentId: "codex"
});
```

### 问题3: 超时

```javascript
// 解决方案：分解任务或使用 session 模式
// 方案1：分解任务
const tasks = [
  "实现数据模型",
  "实现 API 端点",
  "实现中间件",
  "编写测试"
];

for (const task of tasks) {
  await sessions_spawn({
    task,
    runtime: "acp",
    agentId: "codex",
    mode: "run"
  });
}

// 方案2：使用 session 模式
await sessions_spawn({
  task: "实现整个功能",
  runtime: "acp",
  agentId: "codex",
  mode: "session"  // 不会超时
});
```

## 学习路径

### 初学者
1. 理解 ACP 的概念和组成部分
2. 学会基本的编码任务
3. 掌握 agentId 的选择

### 进阶用户
1. 处理复杂的编码任务
2. 与 Git 和 CI/CD 集成
3. 优化任务描述

### 高级用户
1. 构建自动化的编码流水线
2. 实现代码审查自动化
3. 集成到现有工作流

## 参考资源

### 官方文档
- ACP 协议：https://docs.openclaw.ai/concepts/acp
- sessions_spawn: https://docs.openclaw.ai/tools/sessions_spawn

### 相关技能
- coding-agent: 编码任务委托
- github: Git 和 GitHub 操作

## 总结

ACP 集成和 Codex 核心要点：

1. **ACP 协议**: 集成专业编码助手（Codex、Claude Code、Pi）
2. **runtime: "acp"**: 使用 ACP 运行时
3. **agentId 参数**: 选择特定的编码助手
4. **thread 绑定**: Discord 线程集成
5. **适用场景**: 代码生成、审查、重构、Bug 修复、测试
6. **模式选择**: run（一次性）vs session（持久）
7. **任务描述**: 清晰、详细、有要求
8. **上下文提供**: 提供足够的代码和配置

关键实践：
- Codex 用于代码生成和算法实现
- Claude Code 用于代码审查和重构
- Pi 用于代码教学和解释
- 提供详细的任务描述和要求
- 根据任务复杂度选择模式
- 设置合理的超时时间
- 分解复杂任务避免超时

下一步：学习代码生成与架构设计
