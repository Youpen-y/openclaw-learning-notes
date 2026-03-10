# OpenClaw 学习笔记 - 第6讲：跨会话消息传递

## 学习时间
- 2026-03-10 21:35

## 核心概念

### 什么是跨会话消息传递
允许不同的 OpenClaw 会话之间相互发送消息，实现会话间的协作和信息共享。

### 与父子会话的区别

| 特性 | 父子会话 | 跨会话消息 |
|------|---------|-----------|
| 关系 | 父子关系 | 平等关系 |
| 创建 | 父会话创建子会话 | 独立会话互相通信 |
| 生命周期 | 子会话依赖父会话 | 会话独立存在 |
| 使用场景 | 任务分解 | 会话间协作、通知 |

## sessions_send 工具详解

### 基本语法
```javascript
sessions_send({
  sessionKey: string,    // 会话唯一标识（必需）
  message: string,      // 消息内容（必需）
  timeoutSeconds?: number,  // 超时时间（可选）
  label?: string,       // 会话标签（可选，替代 sessionKey）
  agentId?: string      // 代理 ID（可选）
})
```

### 通过 sessionKey 发送
```javascript
// 发送到特定的会话
await sessions_send({
  sessionKey: "subagent-abc123",
  message: "代码审查完成，请查看结果"
});
```

### 通过 label 发送
```javascript
// 发送到具有特定标签的会话
await sessions_send({
  label: "code-reviewer",
  message: "新的代码已提交，请审查"
});
```

### 通过 agentId 发送
```javascript
// 发送到特定代理的所有会话
await sessions_send({
  agentId: "claude-code",
  message: "部署到生产环境"
});
```

## 查找目标会话

### sessions_list 工具

#### 列出所有会话
```javascript
const sessions = await sessions_list();

// 输出示例
[
  {
    sessionKey: "main-session",
    label: "main",
    kind: "main",
    active: true,
    lastMessage: "Hello"
  },
  {
    sessionKey: "subagent-xxx",
    label: "code-reviewer",
    kind: "subagent",
    active: true,
    lastMessage: "审查中..."
  }
]
```

#### 筛选会话
```javascript
// 只列出特定类型的会话
const subagents = await sessions_list({
  kinds: ["subagent"]
});

// 只列出最近活跃的会话
const recent = await sessions_list({
  activeMinutes: 60  // 最近60分钟活跃
});

// 限制返回数量
const top5 = await sessions_list({
  limit: 5
});
```

#### 结合 messageLimit
```javascript
// 获取会话及其最后几条消息
const sessionsWithMessages = await sessions_list({
  messageLimit: 5  // 每个会话返回最后5条消息
});
```

## 使用场景

### 场景1: 子会话完成通知父会话

#### 子会话通知
```javascript
// 子会话（code-reviewer）
const issues = await analyzeCode();

// 子会话主动向父会话发送消息
await sessions_send({
  sessionKey: "parent-session-key",  // 父会话的 sessionKey
  message: `
    代码审查完成！

    发现 ${issues.length} 个问题：
    ${issues.map(i => `- ${i.type}: ${i.severity}`).join('\n')}

    详细报告已保存到 docs/code-review.md
  `
});

// 返回结果
return { success: true, issues };
```

#### 父会话接收通知
```javascript
// 父会话会收到子会话发送的消息
// 可以根据消息内容采取行动
```

### 场景2: 多会话协作

#### 创建多个子会话
```javascript
// 父会话
const docGenerator = await sessions_spawn({
  task: "生成文档",
  label: "doc-gen",
  mode: "session"
});

const codeReviewer = await sessions_spawn({
  task: "审查代码",
  label: "code-reviewer",
  mode: "session"
});
```

#### 子会话间协作
```javascript
// 代码审查完成后，通知文档生成器
const reviewResult = await codeReview();

await sessions_send({
  label: "doc-gen",
  message: `
    代码审查完成，审查结果：
    ${JSON.stringify(reviewResult)}

    请基于审查结果更新文档
  `
});
```

### 场景3: 广播消息到多个会话

#### 广播机制
```javascript
// 获取所有活动会话
const sessions = await sessions_list({ activeMinutes: 30 });

// 向所有会话广播消息
await Promise.all(
  sessions.map(session =>
    sessions_send({
      sessionKey: session.sessionKey,
      message: "系统维护将在 5 分钟后开始"
    })
  )
);
```

### 场景4: 会话间状态同步

#### 共享状态
```javascript
// 会话 A 更新状态
const newState = {
  deploymentStatus: "deploying",
  version: "1.2.0",
  timestamp: Date.now()
};

await sessions_send({
  label: "monitor",
  message: `状态更新：${JSON.stringify(newState)}`
});

// 会话 B（monitor）接收并处理
// 订阅状态变化并采取行动
```

### 场景5: 跨会话请求帮助

#### 子会话请求帮助
```javascript
// 子会话遇到问题
try {
  const result = await complexTask();
} catch (error) {
  // 向父会话请求帮助
  await sessions_send({
    sessionKey: "parent-session-key",
    message: `
      遇到错误，无法完成分析：
      ${error.message}

      需要人工介入或更强大的模型
    `
  });

  // 等待帮助或继续其他任务
}
```

## 消息格式规范

### JSON 消息
```javascript
await sessions_send({
  sessionKey: "...",
  message: JSON.stringify({
    type: "task-update",
    taskId: "123",
    status: "in-progress",
    progress: 50
  })
});
```

### Markdown 消息
```javascript
await sessions_send({
  sessionKey: "...",
  message: `
    # 任务更新

    **状态**: 进行中
    **进度**: 50%

    已完成：
    - [x] 分析代码结构
    - [ ] 生成文档
    - [ ] 部署测试
  `
});
```

### 代码片段
```javascript
await sessions_send({
  sessionKey: "...",
  message: `
    发现问题，需要修复：

    \`\`\`typescript
    // 问题代码
    const query = `SELECT * FROM users WHERE id = ${userId}`;

    // 修复后
    const query = 'SELECT * FROM users WHERE id = $1';
    \`\`\`
  `
});
```

## 超时处理

### 设置超时
```javascript
// 发送消息，设置超时
try {
  await sessions_send({
    sessionKey: "...",
    message: "...",
    timeoutSeconds: 30  // 30秒超时
  });
} catch (error) {
  console.error("发送消息超时:", error);
}
```

### 超时行为
- **超时时间**: 消息发送和等待响应的最大时间
- **超时后**: 抛出超时错误
- **建议**: 根据任务的复杂度设置合理的超时

## 错误处理

### 会话不存在
```javascript
try {
  await sessions_send({
    sessionKey: "non-existent-session",
    message: "..."
  });
} catch (error) {
  console.error("会话不存在:", error.message);
  // 处理：列出可用会话，让用户选择
}
```

### 会话已关闭
```javascript
try {
  await sessions_send({
    sessionKey: "closed-session",
    message: "..."
  });
} catch (error) {
  console.error("会话已关闭:", error.message);
  // 处理：重新创建会话或通知用户
}
```

### 消息被拒绝
```javascript
try {
  await sessions_send({
    sessionKey: "...",
    message: "..."
  });
} catch (error) {
  if (error.message.includes("rejected")) {
    console.error("消息被拒绝:", error.message);
    // 处理：检查消息格式或权限
  }
}
```

## 实践要点

### 1. 会话标识
```javascript
// ✅ 使用有意义的 label
await sessions_spawn({
  task: "...",
  label: "code-reviewer-20260310"  // 包含日期
});

// ✅ 记录 sessionKey
const sessionKey = (await sessions_spawn({ task: "..." })).sessionKey;
console.log("Session key:", sessionKey);

// ❌ 不好的标识
await sessions_spawn({ label: "agent-1" });  // 太通用
```

### 2. 消息格式
```javascript
// ✅ 结构化消息
await sessions_send({
  sessionKey: "...",
  message: JSON.stringify({
    type: "status-update",
    data: { ... }
  })
});

// ❌ 随意消息
await sessions_send({
  sessionKey: "...",
  message: "搞好了"  // 不明确
});
```

### 3. 错误恢复
```javascript
// ✅ 优雅的错误处理
try {
  await sessions_send({
    sessionKey: "...",
    message: "..."
  });
} catch (error) {
  console.error("发送失败:", error);
  // 尝试恢复或通知用户
  await notifyAdmin(error.message);
}
```

### 4. 异步处理
```javascript
// ✅ 并行发送多个消息
await Promise.all([
  sessions_send({ sessionKey: "agent-1", message: "..." }),
  sessions_send({ sessionKey: "agent-2", message: "..." }),
  sessions_send({ sessionKey: "agent-3", message: "..." })
]);

// ❌ 顺序发送（较慢）
await sessions_send({ sessionKey: "agent-1", message: "..." });
await sessions_send({ sessionKey: "agent-2", message: "..." });
await sessions_send({ sessionKey: "agent-3", message: "..." });
```

## 安全考虑

### 1. 消息验证
```javascript
// 发送前验证消息格式
function validateMessage(message) {
  if (!message || typeof message !== "string") {
    throw new Error("无效的消息格式");
  }
  if (message.length > 10000) {
    throw new Error("消息过长");
  }
  return true;
}

await sessions_send({
  sessionKey: "...",
  message: validateMessage(message) ? message : "..."
});
```

### 2. 敏感信息过滤
```javascript
// 过滤敏感信息
function sanitizeMessage(message) {
  return message
    .replace(/API_KEY: \S+/g, "API_KEY: ***")
    .replace(/password: \S+/g, "password: ***");
}

await sessions_send({
  sessionKey: "...",
  message: sanitizeMessage(originalMessage)
});
```

### 3. 权限检查
```javascript
// 检查是否有权限发送消息
async function canSendToSession(sessionKey) {
  const sessions = await sessions_list();
  const session = sessions.find(s => s.sessionKey === sessionKey);
  return session && session.active;
}

if (await canSendToSession(targetSession)) {
  await sessions_send({ sessionKey: targetSession, message: "..." });
} else {
  console.error("无权限发送到该会话");
}
```

## 性能优化

### 1. 批量发送
```javascript
// 批量发送，减少往返次数
const messages = [
  { sessionKey: "agent-1", message: "..." },
  { sessionKey: "agent-2", message: "..." },
  { sessionKey: "agent-3", message: "..." }
];

await Promise.all(
  messages.map(msg => sessions_send(msg))
);
```

### 2. 消息缓存
```javascript
// 缓存会话信息，避免重复查询
let sessionCache = null;

async function getSessions() {
  if (!sessionCache || Date.now() - sessionCache.timestamp > 60000) {
    sessionCache = {
      data: await sessions_list(),
      timestamp: Date.now()
    };
  }
  return sessionCache.data;
}
```

### 3. 心跳机制
```javascript
// 定期发送心跳，保持会话活跃
setInterval(async () => {
  const sessions = await sessions_list({ activeMinutes: 30 });
  await Promise.all(
    sessions.map(session =>
      sessions_send({
        sessionKey: session.sessionKey,
        message: "HEARTBEAT"
      })
    )
  );
}, 300000);  // 每5分钟
```

## 调试技巧

### 1. 记录消息
```javascript
// 记录所有发送的消息
async function logMessage(sessionKey, message) {
  const logEntry = {
    timestamp: new Date().toISOString(),
    sessionKey,
    message: message.substring(0, 200),  // 只记录前200字符
    length: message.length
  };

  fs.appendFileSync(
    "/tmp/sessions_send.log",
    JSON.stringify(logEntry) + "\n"
  );

  return sessions_send({ sessionKey, message });
}
```

### 2. 测试消息发送
```javascript
// 测试发送功能
async function testMessaging() {
  // 创建测试会话
  const testSession = await sessions_spawn({
    task: "等待测试消息",
    label: "test-session",
    mode: "session"
  });

  // 发送测试消息
  const result = await sessions_send({
    sessionKey: testSession.sessionKey,
    message: "测试消息"
  });

  console.log("测试结果:", result);
  return result;
}
```

### 3. 监控消息流量
```javascript
// 监控消息发送情况
const messageStats = {
  sent: 0,
  errors: 0,
  sessions: new Set()
};

async function monitoredSend(sessionKey, message) {
  try {
    await sessions_send({ sessionKey, message });
    messageStats.sent++;
    messageStats.sessions.add(sessionKey);
  } catch (error) {
    messageStats.errors++;
    throw error;
  }
}
```

## 学习路径

### 初学者
1. 理解跨会话通信的基本概念
2. 掌握 sessions_send 的基础用法
3. 学会查找目标会话

### 进阶用户
1. 实现复杂的会话协作
2. 处理错误和超时
3. 优化性能和可靠性

### 高级用户
1. 构建分布式任务系统
2. 实现消息队列和广播机制
3. 优化大规模会话通信

## 参考资源

### 官方文档
- sessions_send: https://docs.openclaw.ai/tools/sessions_send
- sessions_list: https://docs.openclaw.ai/tools/sessions_list
- 会话管理：https://docs.openclaw.ai/concepts/sessions

## 总结

跨会话消息传递核心要点：

1. **平等关系**: 会话间独立，可以互相通信
2. **工具支持**: sessions_send 发送消息，sessions_list 查找会话
3. **灵活定位**: 通过 sessionKey、label、agentId 定位会话
4. **多种格式**: 支持 JSON、Markdown、代码片段等
5. **错误处理**: 处理会话不存在、已关闭、消息被拒绝等情况
6. **超时控制**: 设置合理的超时时间
7. **安全考虑**: 验证消息、过滤敏感信息、检查权限
8. **性能优化**: 批量发送、消息缓存、心跳机制

关键实践：
- 使用有意义的 label 便于引用
- 使用结构化的消息格式
- 实现优雅的错误处理
- 并行发送提高效率
- 过滤敏感信息保护隐私
- 记录日志便于调试

下一步：学习批量执行与任务分解
