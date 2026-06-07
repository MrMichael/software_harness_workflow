# 技能 → 工作流阶段映射

每个阶段对应可用技能，按用途分组。技能名前缀：`superpowers:` = 流程驱动，`ecc:` = 领域专项，`agent-teams:` = 多代理协作，`caveman:` = 代码级操作。

---

## 1. PRD — 需求澄清

| 干什么 | 用什么 |
|--------|--------|
| 需求头脑风暴 | `superpowers:brainstorming` |
| PRD 文档生成 | `ecc:plan-prd` |
| 用户画像/市场分析 | `pm-market-research:research-users` |
| 竞品分析 | `pm-market-research:competitive-analysis` |
| 市场容量估算 | `pm-market-research:market-sizing` |
| 用户旅程地图 | `pm-market-research:customer-journey-map` |
| 需求优先级排序 | `ecc:product-lens` |

---

## 2. Plan — 技术方案

| 干什么 | 用什么 |
|--------|--------|
| 技术方案设计 | `ecc:plan`, `ecc:architect` |
| 代码架构审计 | `ecc:agent-architecture-audit` |
| 方案评审 | `ecc:council` |
| API 契约设计 | `ecc:api-design` |
| 数据库设计 | `ecc:database-migrations`, `ecc:postgres-patterns` |
| 异步任务编排 | `ecc:django-celery` / `ecc:backend-patterns` |
| 任务拆解 + 依赖编排 | `agent-teams:task-coordination-strategies` |
| 方案文档输出 | `superpowers:writing-plans` |
| 多方案并行规划 | `ecc:multi-plan` |

---

## 3. TDD — 测试先行

| 干什么 | 用什么 |
|--------|--------|
| TDD 红绿重构循环 | `superpowers:test-driven-development` |
| 工作流编排 | `ecc:tdd-workflow` |
| 单元测试生成 | `ecc:python-testing` / `ecc:go-test` / `ecc:rust-test` / `ecc:react-test` / `ecc:kotlin-test` / `ecc:flutter-test` / `ecc:cpp-test` / `ecc:csharp-testing` / `ecc:fsharp-testing` / `ecc:perl-testing` |
| 覆盖率阈值检查 | `ecc:test-coverage` |
| E2E 测试 | `ecc:e2e-testing` |
| 浏览器端 QA | `ecc:browser-qa` |
| AI 回归测试 | `ecc:ai-regression-testing` |
| PR 测试质量审查 | `ecc:pr-test-analyzer` |

---

## 4. Log — 日志规范

| 干什么 | 用什么 |
|--------|--------|
| 关键节点埋点 | `ecc:checkpoint` |
| 错误处理规范 | `ecc:error-handling` |
| 静默失败扫描 | `ecc:silent-failure-hunter` |
| 生产就绪审计 | `ecc:production-audit` |
| 可观测性模式 | `ecc:backend-patterns` (含 tracing/logging/metrics) |

---

## 5. Feature Dev — 编码

### 流程驱动
| 干什么 | 用什么 |
|--------|--------|
| 分支 + TDD + 提交 | `ecc:feature-dev` |
| 完整 PRP 实现 | `ecc:prp-implement` |
| 执行计划 | `superpowers:executing-plans` |
| 子代理驱动开发 | `superpowers:subagent-driven-development` |
| 完成开发分支 | `superpowers:finishing-a-development-branch` |
| 并行工作树隔离 | `superpowers:using-git-worktrees` |

### 代码操作
| 干什么 | 用什么 |
|--------|--------|
| 手术级编辑 (1-2 文件) | `caveman:cavecrew-builder` |
| 代码定位/调用链探索 | `caveman:cavecrew-investigator` |
| Generate-Validate 循环 | `ecc:gan-build` |
| 验证闭环 | `superpowers:verification-before-completion` |
| 代码简化 | `simplify` skill |

### 多代理协作
| 干什么 | 用什么 |
|--------|--------|
| 并行功能开发 | `agent-teams:parallel-feature-development` |
| 团队组建 + 开发 | `agent-teams:team-feature` |
| 任务委派 | `agent-teams:team-delegate` |
| 团队编排 | `ecc:team-agent-orchestration` |

### 语言专项
| 干什么 | 用什么 |
|--------|--------|
| Python | `ecc:python-patterns`, `ecc:django-patterns`, `ecc:fastapi-patterns` |
| Go | `ecc:golang-patterns` |
| Rust | `ecc:rust-patterns` |
| React | `ecc:react-patterns`, `ecc:nextjs-turbopack` |
| Kotlin | `ecc:kotlin-patterns`, `ecc:kotlin-coroutines-flows`, `ecc:kotlin-ktor-patterns` |
| Flutter | `ecc:dart-flutter-patterns` |
| Swift | `ecc:swiftui-patterns`, `ecc:swift-concurrency-6-2` |
| Java | `ecc:springboot-patterns`, `ecc:quarkus-patterns` |
| .NET | `ecc:dotnet-patterns` |
| Laravel | `ecc:laravel-patterns` |
| NestJS | `ecc:nestjs-patterns` |

### 构建报错修复
| 干什么 | 用什么 |
|--------|--------|
| 通用构建修复 | `ecc:build-fix` |
| Rust | `ecc:rust-build` |
| Go | `ecc:go-build` |
| React | `ecc:react-build` |
| Kotlin | `ecc:kotlin-build` / `ecc:gradle-build` |
| Flutter | `ecc:flutter-build` |
| C++ | `ecc:cpp-build` |
| Java | `ecc:java-build-resolver` |

---

## 6. Review — 代码评审

### 发起与流程
| 干什么 | 用什么 |
|--------|--------|
| 请求 Review | `superpowers:requesting-code-review` |
| 接收 Review 反馈 | `superpowers:receiving-code-review` |
| 团队审查 | `agent-teams:team-review` |
| PR 审查流程 | `ecc:pr`, `ecc:review-pr` |
| 多维度并行评审 | `agent-teams:multi-reviewer-patterns` |

### 评审维度
| 维度 | 用什么 |
|------|--------|
| 正确性 | `ecc:code-review`, `ecc:silent-failure-hunter` |
| 安全 | `ecc:security-scan`, `ecc:security-review`, `ecc:security-bounty-hunter` |
| 性能 | `ecc:performance-optimizer`, `chrome-devtools-mcp:performance_start_trace` |
| 可观测 | `ecc:checkpoint`, `ecc:error-handling` |
| 代码简洁 | `caveman:caveman-review`, `caveman:cavecrew-reviewer` |
| 类型设计 | `ecc:type-design-analyzer` |
| 注释质量 | `ecc:comment-analyzer` |
| 重构/死代码清理 | `ecc:refactor-clean` |

### 语言专项审查
| 语言 | 用什么 |
|------|--------|
| Python | `ecc:python-reviewer` |
| Go | `ecc:go-reviewer` |
| Rust | `ecc:rust-reviewer` |
| React/TypeScript | `ecc:react-reviewer` |
| Kotlin | `ecc:kotlin-reviewer` |
| Java | `ecc:java-reviewer` |
| Swift | `ecc:swift-reviewer` |
| C++ | `ecc:cpp-reviewer` |
| C# | `ecc:csharp-reviewer` |
| F# | `ecc:fsharp-reviewer` |
| Django | `ecc:django-reviewer` |
| FastAPI | `ecc:fastapi-reviewer` |
| Flutter | `ecc:flutter-reviewer` |
| Database/SQL | `ecc:database-reviewer` |

---

## 7. Debug & Verify — 验证闭环

| 干什么 | 用什么 |
|--------|--------|
| 系统化调试 | `superpowers:systematic-debugging` |
| 并行假设验证 | `agent-teams:parallel-debugging` |
| 团队调试 | `agent-teams:team-debug` |
| 单假设深挖 | `agent-teams:team-debugger` |
| 浏览器 UI 调试 | `chrome-devtools-mcp:troubleshooting` |
| 内存泄漏定位 | `chrome-devtools-mcp:memory-leak-debugging` |
| 复现测试补写 | `superpowers:test-driven-development` |
| 行为验证 | `superpowers:verification-before-completion`, `verify` skill |
| 验收标准逐条确认 | 手工 — 无专用技能，对照 PRD 清单 |
| 日志输出检查 | `ecc:checkpoint` |
| 经验沉淀 | `ecc:learn`, `ecc:learn-eval` |

---

## 8. CI/CD — 自动化流水线

| 干什么 | 用什么 |
|--------|--------|
| 质量门禁 | `ecc:quality-gate` |
| 环境标准化/可复现 | `ecc:flox-environments` |
| 部署模式 | `ecc:deployment-patterns` |
| 进程管理 | `ecc:pm2` |
| GateGuard 文件安全 | `ecc:gateguard` (Fact-Forcing Gate) |
| 配置管理 | `update-config` skill |
| 权限审批最小化 | `fewer-permission-prompts` skill |

---

## 9. Release — 发布

| 干什么 | 用什么 |
|--------|--------|
| 灰度/金丝雀部署 | `ecc:promote` |
| 监控告警 | `ecc:canary-watch` |
| 生产环境审计 | `ecc:production-audit` |
| 成本报告 | `ecc:cost-report` |
| 前端性能审计 | `chrome-devtools-mcp:lighthouse_audit` |
| SEO 审计 | `ecc:seo` |
| 性能追踪 | `chrome-devtools-mcp:debug-optimize-lcp` |
| 回滚执行 | 手工 — 按 DEV-WORKFLOW.md 回滚条件触发 |

---

## 贯穿全流程

| 干什么 | 用什么 |
|--------|--------|
| 团队组建 | `agent-teams:team-spawn`, `agent-teams:team-composition-patterns` |
| 团队通信 | `agent-teams:team-communication-protocols` |
| 团队状态查看 | `agent-teams:team-status` |
| 团队关停 | `agent-teams:team-shutdown` |
| 工作树隔离 | `superpowers:using-git-worktrees` |
| 文档/代码地图更新 | `ecc:update-docs`, `ecc:update-codemaps` |
| 对话持久化 | `ecc:save-session`, `ecc:resume-session` |
| 知识沉淀 | `ecc:learn`, `ecc:learn-eval` |
| 成本追踪 | `ecc:cost-tracking` |
| Token 预算控制 | `ecc:token-budget-advisor` |
| Token 优化 | `caveman:caveman-compress` |
| CLI Token 节省 | `rtk` (Rust Token Killer) |
| 自动化循环 | `ecc:autonomous-loops`, `ecc:santa-loop` |
| Skill 健康检查 | `ecc:skill-health` |
| Skill 发现 | `find-skills` |
| Harness 审计 | `ecc:harness-audit`, `ecc:harness-optimizer` |

---

## 高频组合套路

### 新功能开发（单人/小团队）
```
brainstorming → plan → tdd-workflow → feature-dev → code-review → verify
```

### 多代理并行开发（大功能）
```
writing-plans → team-spawn → task-coordination-strategies 
→ parallel-feature-development（并行编码，git worktrees 隔离）
→ multi-reviewer-patterns（正确性/安全/性能/可观测四维并行审查）
→ team-shutdown
```

### Bug 修复
```
systematic-debugging → test-driven-development（补复现测试）→ cavecrew-builder（手术修复）→ verify
```

### 发布上线
```
quality-gate → promote（灰度）→ canary-watch（监控）→ production-audit → cost-report
```
