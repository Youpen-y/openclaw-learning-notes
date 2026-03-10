# OpenClaw 学习笔记 - 第7讲：批量执行与任务分解

## 学习时间
- 2026-03-10 21:44

## 核心概念

### 什么是批量执行
批量执行是指同时创建多个子会话（subagent），并行处理多个独立的任务，从而提高整体效率。

### 什么是任务分解
将复杂的大任务拆分为多个小的、可并行的子任务，每个子任务由一个 subagent 处理。

## 任务分解策略

### 策略1: 按文件/模块分解

#### 场景：代码审查
```javascript
// ❌ 单个 agent 处理所有文件
const result = await sessions_spawn({
  task: "审查整个项目的代码",
  cwd: "/home/user/project"
});

// ✅ 按模块分解任务
const modules = [
  "src/api",
  "src/auth",
  "src/db",
  "src/utils"
];

const tasks = modules.map(module =>
  sessions_spawn({
    task: `审查 ${module} 目录下的代码`,
    cwd: "/home/user/project"
  })
);

const results = await Promise.all(tasks);
```

### 策略2: 按功能分解

#### 场景：文档生成
```javascript
// 按文档类型分解
const docTasks = [
  {
    task: "生成 API 文档",
    label: "api-doc",
    cwd: "/home/user/project"
  },
  {
    task: "生成用户指南",
    label: "user-guide",
    cwd: "/home/user/project"
  },
  {
    task: "生成架构文档",
    label: "architecture-doc",
    cwd: "/home/user/project"
  },
  {
    task: "生成部署文档",
    label: "deployment-doc",
    cwd: "/home/user/project"
  }
];

const docs = await Promise.all(
  docTasks.map(config => sessions_spawn(config))
);
```

### 策略3: 按数据集分解

#### 场景：数据分析
```javascript
// 按数据分片处理
const datasets = [
  "data/q1-2026.csv",
  "data/q2-2026.csv",
  "data/q3-2026.csv",
  "data/q4-2026.csv"
];

const analysisTasks = datasets.map(dataset =>
  sessions_spawn({
    task: `分析 ${dataset} 的销售数据`,
    attachments: [{
      name: dataset,
      content: fs.readFileSync(dataset, 'utf8')
    }]
  })
);

const analysisResults = await Promise.all(analysisTasks);
```

### 策略4: 按优先级分解

#### 场景：安全检查
```javascript
// 按严重程度分类
const securityTasks = [
  {
    task: "检查 SQL 注入漏洞",
    priority: "critical"
  },
  {
    task: "检查 XSS 漏洞",
    priority: "critical"
  },
  {
    task: "检查 CSRF 漏洞",
    priority: "high"
  },
  {
    task: "检查错误信息泄露",
    priority: "medium"
  }
];

// 优先执行关键任务
const criticalTasks = securityTasks.filter(t => t.priority === "critical");
const otherTasks = securityTasks.filter(t => t.priority !== "critical");

const criticalResults = await Promise.all(
  criticalTasks.map(t => sessions_spawn(t))
);

const otherResults = await Promise.all(
  otherTasks.map(t => sessions_spawn(t))
);
```

## 并行执行模式

### 模式1: 完全并行（Promise.all）

```javascript
// 所有任务同时开始
const tasks = [
  sessions_spawn({ task: "任务1" }),
  sessions_spawn({ task: "任务2" }),
  sessions_spawn({ task: "任务3" }),
  sessions_spawn({ task: "任务4" })
];

// 等待所有任务完成
const results = await Promise.all(tasks);

// 结果顺序与任务顺序一致
console.log("结果1:", results[0]);
console.log("结果2:", results[1]);
```

### 模式2: 限制并发（Promise Pool）

```javascript
// 限制同时运行的任务数量
async function limitedParallel(tasks, limit) {
  const results = [];
  const executing = [];

  for (const task of tasks) {
    const promise = sessions_spawn(task).then(result => {
      executing.splice(executing.indexOf(promise), 1);
      return result;
    });

    results.push(promise);
    executing.push(promise);

    if (executing.length >= limit) {
      await Promise.race(executing);
    }
  }

  return Promise.all(results);
}

// 使用：最多同时运行 3 个任务
const results = await limitedParallel(tasks, 3);
```

### 模式3: 流水线（Pipeline）

```javascript
// 任务按顺序执行，但每阶段并行
async function pipelineStages(stages) {
  let data = stages[0].input;

  for (const stage of stages) {
    console.log(`执行阶段: ${stage.name}`);

    const tasks = stage.tasks.map(task =>
      sessions_spawn({ task, ...data })
    );

    const results = await Promise.all(tasks);
    data = stage.process(results);

    console.log(`阶段 ${stage.name} 完成`);
  }

  return data;
}

// 示例：代码处理流水线
await pipelineStages([
  {
    name: "代码分析",
    input: { files: allFiles },
    tasks: [
      { task: "分析 A 模块" },
      { task: "分析 B 模块" },
      { task: "分析 C 模块" }
    ],
    process: results => ({ analyses: results })
  },
  {
    name: "代码审查",
    input: null,  // 使用上阶段的输出
    tasks: [
      { task: "审查分析结果1" },
      { task: "审查分析结果2" },
      { task: "审查分析结果3" }
    ],
    process: results => ({ reviews: results })
  },
  {
    name: "生成报告",
    input: null,
    tasks: [
      { task: "汇总审查结果" }
    ],
    process: results => ({ report: results[0] })
  }
]);
```

### 模式4: Map-Reduce

```javascript
// Map 阶段：并行处理数据
async function mapReduce(data, mapTask, reduceTask) {
  console.log("Map 阶段：并行处理数据");

  // Map: 每个数据项由一个 agent 处理
  const mapResults = await Promise.all(
    data.map(item =>
      sessions_spawn({
        task: mapTask,
        attachments: [{ name: "data.json", content: JSON.stringify(item) }]
      })
    )
  );

  console.log("Reduce 阶段：汇总结果");

  // Reduce: 汇总所有结果
  const reduceResult = await sessions_spawn({
    task: reduceTask,
    attachments: [{
      name: "results.json",
      content: JSON.stringify(mapResults)
    }]
  });

  return reduceResult;
}

// 示例：日志分析
const logFiles = fs.readdirSync("/var/logs").filter(f => f.endsWith(".log"));

const analysis = await mapReduce(
  logFiles,
  "分析日志文件，提取错误信息",
  "汇总所有错误信息，生成统计报告"
);
```

## 错误处理

### 1. 单个任务失败

```javascript
// ✅ 使用 Promise.allSettled 处理部分失败
const tasks = [
  sessions_spawn({ task: "任务1" }),
  sessions_spawn({ task: "任务2" }),
  sessions_spawn({ task: "任务3" })
];

const results = await Promise.allSettled(tasks);

const succeeded = results.filter(r => r.status === "fulfilled");
const failed = results.filter(r => r.status === "rejected");

console.log("成功:", succeeded.length);
console.log("失败:", failed.length);

// 处理失败的任务
failed.forEach(failure => {
  console.error("任务失败:", failure.reason);
});
```

### 2. 超时控制

```javascript
// 为每个任务设置超时
async function withTimeout(task, timeoutMs) {
  return Promise.race([
    sessions_spawn(task),
    new Promise((_, reject) =>
      setTimeout(() => reject(new Error("Timeout")), timeoutMs)
    )
  ]);
}

const tasks = [
  withTimeout({ task: "快速任务" }, 30000),
  withTimeout({ task: "慢任务" }, 60000),
  withTimeout({ task: "普通任务" }, 45000)
];
```

### 3. 重试机制

```javascript
// 失败后重试
async function retryTask(task, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await sessions_spawn(task);
    } catch (error) {
      console.log(`重试 ${i + 1}/${maxRetries}`);
      if (i === maxRetries - 1) throw error;
      await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
    }
  }
}

// 对所有任务应用重试
const tasks = [
  retryTask({ task: "任务1" }),
  retryTask({ task: "任务2" }),
  retryTask({ task: "任务3" })
];
```

## 结果聚合

### 1. 简单聚合

```javascript
const tasks = [
  sessions_spawn({ task: "统计 A 类别" }),
  sessions_spawn({ task: "统计 B 类别" }),
  sessions_spawn({ task: "统计 C 类别" })
];

const results = await Promise.all(tasks);

// 汇总结果
const summary = {
  total: results.reduce((sum, r) => sum + r.count, 0),
  categories: results.map(r => ({
    name: r.category,
    count: r.count
  }))
};

console.log("汇总结果:", summary);
```

### 2. 结构化聚合

```javascript
const tasks = [
  sessions_spawn({ task: "分析模块 A", label: "module-a" }),
  sessions_spawn({ task: "分析模块 B", label: "module-b" }),
  sessions_spawn({ task: "分析模块 C", label: "module-c" })
];

const results = await Promise.all(tasks);

// 构建结构化报告
const report = {
  timestamp: new Date().toISOString(),
  modules: results.map(result => ({
    name: result.moduleName,
    issues: result.issues,
    complexity: result.complexity
  })),
  summary: {
    totalIssues: results.reduce((sum, r) => sum + r.issues.length, 0),
    avgComplexity: results.reduce((sum, r) => sum + r.complexity, 0) / results.length
  },
  recommendations: results.flatMap(r => r.recommendations)
};
```

### 3. 增量聚合

```javascript
// 分批处理并增量聚合
async function incrementalAggregate(data, batchSize, processFn, aggregateFn) {
  let aggregatedResult = null;

  for (let i = 0; i < data.length; i += batchSize) {
    const batch = data.slice(i, i + batchSize);

    console.log(`处理批次 ${i / batchSize + 1}`);

    const batchResults = await Promise.all(
      batch.map(item => sessions_spawn({ task: processFn(item) }))
    );

    aggregatedResult = aggregateFn(aggregatedResult, batchResults);
  }

  return aggregatedResult;
}

// 使用示例
const aggregatedAnalysis = await incrementalAggregate(
  allFiles,
  5,  // 每批5个文件
  file => `分析文件 ${file}`,
  (acc, batch) => ({
    ...acc,
    filesProcessed: (acc?.filesProcessed || 0) + batch.length,
    issues: [...(acc?.issues || []), ...batch.flatMap(b => b.issues)]
  })
);
```

## 资源管理

### 1. 并发控制

```javascript
// 根据系统资源动态调整并发
async function dynamicParallel(tasks, maxConcurrent) {
  const results = [];
  const executing = [];

  for (const task of tasks) {
    // 检查系统负载
    const load = await getSystemLoad();
    const adjustedLimit = load > 0.8 ? maxConcurrent / 2 : maxConcurrent;

    while (executing.length >= adjustedLimit) {
      await Promise.race(executing);
    }

    const promise = sessions_spawn(task).then(result => {
      executing.splice(executing.indexOf(promise), 1);
      return result;
    });

    executing.push(promise);
    results.push(promise);
  }

  return Promise.all(results);
}
```

### 2. 内存管理

```javascript
// 分批处理大文件，避免内存溢出
async function batchProcessLargeFile(filePath, chunkSize, batchSize) {
  const stream = fs.createReadStream(filePath);
  let buffer = "";
  let chunks = [];

  for await (const chunk of stream) {
    buffer += chunk;

    if (buffer.length >= chunkSize) {
      chunks.push(buffer);
      buffer = "";

      // 每收集 batchSize 个 chunks 处理一次
      if (chunks.length >= batchSize) {
        const results = await Promise.all(
          chunks.map(chunk =>
            sessions_spawn({
              task: "处理数据块",
              attachments: [{ name: "chunk.txt", content: chunk }]
            })
          )
        );

        // 处理结果
        await processResults(results);

        // 清理
        chunks = [];
      }
    }
  }

  // 处理剩余的 chunks
  if (chunks.length > 0) {
    const results = await Promise.all(
      chunks.map(chunk =>
        sessions_spawn({
          task: "处理数据块",
          attachments: [{ name: "chunk.txt", content: chunk }]
        })
      )
    );
    await processResults(results);
  }
}
```

### 3. 会话清理

```javascript
// 确保任务完成后清理会话
async function cleanParallel(tasks, cleanup = "delete") {
  const promises = tasks.map(task =>
    sessions_spawn({ ...task, cleanup })
      .then(result => ({ result, success: true }))
      .catch(error => ({ error, success: false }))
  );

  const results = await Promise.all(promises);

  // 记录失败的会话
  const failed = results.filter(r => !r.success);
  if (failed.length > 0) {
    console.error("以下任务失败:", failed);
  }

  return results;
}
```

## 实践案例

### 案例1: 代码库全面审查

```javascript
// 获取所有代码文件
const codeFiles = await findCodeFiles("/home/user/project");

// 按模块分组
const modules = groupByModule(codeFiles);

// 为每个模块创建审查任务
const reviewTasks = Object.entries(modules).map(([module, files]) =>
  sessions_spawn({
    task: `
      审查模块 ${module} 的代码：
      文件列表：
      ${files.join('\n      ')}

      检查项目：
      1. 安全漏洞
      2. 性能问题
      3. 代码质量
      4. 错误处理

      返回 JSON 格式的报告
    `,
    label: `review-${module}`,
    mode: "run",
    cleanup: "delete"
  })
);

// 并行执行，限制并发
const results = await limitedParallel(reviewTasks, 3);

// 生成总报告
const report = generateSummaryReport(results);
await write({
  path: "/home/user/project/docs/code-review-summary.md",
  content: report
});
```

### 案例2: 日志分析系统

```javascript
// 获取所有日志文件
const logFiles = glob.sync("/var/logs/app/*.log");

// 按日期分组
const logsByDate = groupByDate(logFiles);

// 为每天创建分析任务
const analysisTasks = Object.entries(logsByDate).map(([date, files]) =>
  sessions_spawn({
    task: `
      分析 ${date} 的日志文件：
      ${files.join('\n      ')}

      提取：
      1. 错误信息
      2. 性能指标
      3. 用户活动
      4. 异常模式

      返回 JSON 格式的统计数据
    `,
    label: `log-analysis-${date}`,
    mode: "run"
  })
);

// 并行分析
const analyses = await Promise.all(analysisTasks);

// 聚合所有分析结果
const trendAnalysis = await sessions_spawn({
  task: `
    分析以下日志统计数据，生成趋势报告：
    ${JSON.stringify(analyses)}

    报告应包含：
    1. 错误趋势
    2. 性能变化
    3. 用户活跃度
    4. 异常检测
  `,
  attachments: [{
    name: "analyses.json",
    content: JSON.stringify(analyses)
  }]
});
```

### 案例3: 文档生成系统

```javascript
// 定义文档类型和源数据
const docConfigs = [
  {
    type: "api",
    source: "src/api/**/*.ts",
    template: "templates/api.md",
    output: "docs/api.md"
  },
  {
    type: "guide",
    source: "README.md",
    template: "templates/guide.md",
    output: "docs/user-guide.md"
  },
  {
    type: "architecture",
    source: "src/**/*.ts",
    template: "templates/arch.md",
    output: "docs/architecture.md"
  }
];

// 为每种文档类型创建生成任务
const docTasks = docConfigs.map(config =>
  sessions_spawn({
    task: `
      生成 ${config.type} 文档：
      1. 读取源文件：${config.source}
      2. 提取结构和信息
      3. 应用模板：${config.template}
      4. 生成文档

      输出到：${config.output}
    `,
    label: `doc-gen-${config.type}`,
    cwd: "/home/user/project",
    mode: "run"
  })
);

// 并行生成所有文档
const docs = await Promise.all(docTasks);

// 创建文档索引
const index = `
# 项目文档

${docConfigs.map((config, i) => `
## ${config.type.toUpperCase()} 文档

${docs[i].summary}

[查看完整文档](${config.output})
`).join('\n')}

生成时间: ${new Date().toISOString()}
`;

await write({
  path: "/home/user/project/docs/INDEX.md",
  content: index
});
```

## 最佳实践

### 1. 任务独立性
```javascript
// ✅ 好：任务相互独立
const tasks = [
  { task: "审查文件A" },
  { task: "审查文件B" },
  { task: "审查文件C" }
];

// ❌ 差：任务有依赖
const tasks = [
  { task: "审查文件A" },
  { task: "基于A的结果审查文件B" },  // 依赖A
  { task: "基于B的结果审查文件C" }   // 依赖B
];
```

### 2. 合理的批次大小
```javascript
// ✅ 好：根据任务复杂度调整批次
const batchSize = estimateTaskComplexity(tasks) > 100 ? 3 : 10;

// ❌ 差：固定的批次大小
const batchSize = 10;  // 对所有任务都一样
```

### 3. 错误隔离
```javascript
// ✅ 好：单个失败不影响其他
const results = await Promise.allSettled(tasks);

// ❌ 差：一个失败导致全部失败
const results = await Promise.all(tasks);
```

### 4. 资源监控
```javascript
// ✅ 好：监控资源使用
const tasks = await monitorResources(tasks);

// ❌ 差：无限制地创建任务
const tasks = [];
for (let i = 0; i < 1000; i++) {
  tasks.push(sessions_spawn({ task: `任务${i}` }));
}
```

## 学习路径

### 初学者
1. 理解任务分解的基本概念
2. 掌握 Promise.all 并行执行
3. 学会简单的结果聚合

### 进阶用户
1. 实现限制并发控制
2. 处理错误和超时
3. 优化资源使用

### 高级用户
1. 实现复杂的工作流（Pipeline, Map-Reduce）
2. 优化大规模任务执行
3. 构建自动化的批量处理系统

## 参考资源

### 官方文档
- sessions_spawn: https://docs.openclaw.ai/tools/sessions_spawn
- subagents: https://docs.openclaw.ai/tools/subagents
- 最佳实践：https://docs.openclaw.ai/concepts/best-practices

## 总结

批量执行与任务分解核心要点：

1. **任务分解**: 将大任务拆分为小的、可并行的子任务
2. **分解策略**: 按文件/模块、功能、数据集、优先级
3. **并行模式**: 完全并行、限制并发、流水线、Map-Reduce
4. **错误处理**: Promise.allSettled、超时控制、重试机制
5. **结果聚合**: 简单聚合、结构化聚合、增量聚合
6. **资源管理**: 并发控制、内存管理、会话清理
7. **最佳实践**: 任务独立、合理批次、错误隔离、资源监控

关键实践：
- 任务应相互独立，避免依赖
- 使用 Promise.allSettled 处理部分失败
- 限制并发数量，避免资源耗尽
- 分批处理大数据，避免内存溢出
- 监控资源使用，动态调整并发
- 确保任务完成后清理会话

下一步：学习 ACP 集成和 Codex
