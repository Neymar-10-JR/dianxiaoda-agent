# 店小答｜电商客服 Agent

面向电商售前咨询和售后办理，支持知识库问答、订单与物流查询，以及经用户确认后提交售后申请。Agent 使用 ReAct 组织多步任务，通过 MCP 调用商城工具，并将会话与执行状态持久化到 PostgreSQL。

**技术栈**　Java 17 · Spring Boot · AgentScope Java · MCP · PostgreSQL / pgvector · Redis / Redisson · React

## 技术亮点

| 亮点 | 实现与源码 |
| --- | --- |
| Agent 任务编排与工具协作 | ReAct 根据中间结果选择下一步。比如先查订单，再将真实运单号传给物流工具。MCP Client 发现远端工具后，项目将其包装为本地代理并注册到 Agent。 [Agent 装配](agent/src/main/java/com/nageoffer/ai/ragent/agent/config/ReActAgentProvider.java) · [工具注册](agent/src/main/java/com/nageoffer/ai/ragent/agent/tool/AgentToolCatalog.java) |
| Agent 决策可靠性 | 工具选择规则区分静态政策和实时业务数据。订单指代不清时先查候选并请用户确认，关键业务参数从查询结果或用户明确提供的信息获得。 [工具选择与订单变更规则](resources/database/upgrades/v2.0.0/261009_agent_skill_rule.sql) |
| 上下文管理与 Token 优化 | 按上下文水位裁剪历史工具结果或摘要早期对话。裁剪保留调用与结果的对应关系，摘要保留近期原文。 [上下文处理入口](agent/src/main/java/com/nageoffer/ai/ragent/agent/memory/AgentContextCompactionMiddleware.java) |
| Skills 按需加载机制 | Agent 先看到技能目录，再按需加载手册。中间件根据加载标记过滤模型可见的工具，代理在实际执行前复查。 [技能遮蔽中间件](agent/src/main/java/com/nageoffer/ai/ragent/agent/skill/AgentSkillMaskingMiddleware.java) · [工具代理](agent/src/main/java/com/nageoffer/ai/ragent/agent/tool/McpToolProxy.java) |
| 跨会话长期记忆 | 按用户抽取稳定事实和偏好，新会话按用户读取并注入模型输入。后台写入时将游标推进和记忆变更放进同一事务。 [记忆学习](agent/src/main/java/com/nageoffer/ai/ragent/agent/memory/AgentMemoryLearner.java) · [记忆提交](agent/src/main/java/com/nageoffer/ai/ragent/agent/memory/AgentMemoryRepository.java) |
| Agent 执行安全与业务一致性 | 用户批准后，从服务端状态读取原工具参数。商城修改订单的 SQL 按用户、订单号和可修改状态限制写入。 [确认恢复](agent/src/main/java/com/nageoffer/ai/ragent/agent/service/impl/AgentChatServiceImpl.java) · [条件更新](mcp-server/src/main/java/com/nageoffer/ai/ragent/mcp/dao/mapper/OrderMapper.java) |
| Agent 自动化测评与模型选型 | 可通过 Langfuse 查阅推理和工具轨迹，用业务终态与回执判定任务结果，再开展模型对照。检索证据评测入口保留在本仓库，端到端回放脚本及用例见独立评测项目。 [轨迹采集](agent/src/main/java/com/nageoffer/ai/ragent/agent/trace/AgentTraceEnrichmentMiddleware.java) · [检索评测入口](rag/src/main/java/com/nageoffer/ai/ragent/rag/eval/EvalController.java) · [评测目录说明](resources/regression/README.md) |
| Agent 会话持久化与中断恢复 | 通过 PostgreSQL 的 `AgentStateStore` 保存执行上下文。恢复时按用户和会话读取待确认调用，流式请求结束时归还运行资源。 [状态存储](agent/src/main/java/com/nageoffer/ai/ragent/agent/state/PgAgentStateStore.java) · [运行资源管理](agent/src/main/java/com/nageoffer/ai/ragent/agent/service/handler/AgentRunHandle.java) |

## 本地运行

### 准备环境和数据

1. 准备 **JDK 17**、Node.js / npm、带 **pgvector** 扩展的 PostgreSQL 和 Redis。使用本地测试库与测试账号进行商城演示。
2. 主库默认为 `ragent`，新环境按 [数据库初始化说明](resources/database/README.md) 顺序执行 `schema_pg.sql` 和 `init_data_pg.sql`。
3. 配置主应用的 PostgreSQL、Redis 和所用模型。当前仓库的 Agent 默认选用 DeepSeek，对应的模型凭据从 `DEEPSEEK_API_KEY` 读取。 [主应用配置](bootstrap/src/main/resources/application.yaml)
4. 配置商城 MCP 的独立数据库连接，默认库名为 `ragent_bit`。服务启动时初始化商城表结构。要复现售后案例，还需准备匹配登录用户的测试订单，以及适用的知识库和工具配置。 [商城 MCP 配置](mcp-server/src/main/resources/application.yml) · [商城表结构](mcp-server/src/main/resources/db/bit-schema.sql) · [初始化素材说明](resources/initializer/README.md)

### 构建与启动

在仓库根目录构建应用和 MCP Server。

```bash
./mvnw -pl bootstrap,mcp-server -am -DskipTests package
```

在不同终端依次启动商城 MCP（默认 `9099`）和主应用（默认 `9090`）。

```bash
java -jar mcp-server/target/mcp-server-0.0.1-SNAPSHOT.jar
```

```bash
java -jar bootstrap/target/bootstrap-0.0.1-SNAPSHOT.jar
```

启动前端后，打开 `http://localhost:5173`。

```bash
cd frontend
npm ci
npm run dev
```



