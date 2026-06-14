# Spring Boot + LangChain4j Agent 智能体框架底座设计文档

> 版本：v0.1（草案）
> 日期：2026-06-14
> 状态：设计评审中

---

## 1. 背景与目标

### 1.1 背景
当前业务需要一个**可复用、可扩展的智能体（Agent）框架底座**，让上层业务团队无需关心 LLM 调用、工具编排、记忆管理、RAG 检索等底层细节，只需声明式地定义「Agent + 工具 + 知识库」即可快速交付智能体应用。

技术选型采用 **Java + Spring Boot + LangChain4j（最新版）**，原因：
- 团队 Java 技术栈成熟，与现有微服务体系无缝集成（Spring Cloud / 配置中心 / 链路追踪）。
- LangChain4j 1.x 已 GA，提供了 `AiServices` 声明式 Agent、`@Tool` 工具调用、`ChatMemory`、RAG（`RetrievalAugmentor`）等完整能力，并支持多模型 Provider（Anthropic Claude / OpenAI / 本地模型等）。
- Spring Boot 提供 IoC、AutoConfiguration、Actuator 可观测性，适合做"框架底座"。

### 1.2 设计目标
| 目标 | 说明 |
|---|---|
| **声明式** | 业务方用注解/配置定义 Agent，框架自动织入模型、工具、记忆、RAG |
| **可插拔** | 模型 Provider、向量库、工具、记忆策略均可替换 |
| **多 Agent 编排** | 支持单 Agent、工具型 Agent、多 Agent 协作（Router / Supervisor） |
| **流式输出** | 原生支持 SSE / WebFlux 流式响应，适配前端打字机效果 |
| **可观测** | Token 用量、调用链、工具执行、成本统计全链路可追踪 |
| **生产可用** | 限流、超时、重试、降级、鉴权、多租户隔离 |

### 1.3 非目标（本期不做）
- 模型训练 / 微调（仅做推理编排）。
- 复杂工作流可视化编排引擎（后续可对接，本期以代码/配置为主）。
- 前端 UI（仅提供后端 API）。

---

## 2. 技术栈与版本

| 组件 | 选型 | 版本（建议） | 说明 |
|---|---|---|---|
| JDK | OpenJDK | **21 (LTS)** | 使用虚拟线程（Loom）承载高并发 IO |
| 构建 | Maven | 3.9+ | 多模块聚合工程 |
| 框架 | Spring Boot | **3.3.x / 3.4.x** | WebFlux + Web 混合 |
| Agent 框架 | LangChain4j | **1.x（最新 GA）** | 核心能力来源 |
| LLM Provider | `langchain4j-anthropic` | 跟随 1.x | **默认 Claude**，详见 §4.1 |
| 向量库 | PGVector / Milvus / Redis | 可选 | 默认 PGVector（与业务库共用 PG） |
| 关系库 | PostgreSQL | 15+ | 会话、审计、配置持久化 |
| 缓存 | Redis | 7+ | 会话记忆、限流、分布式锁 |
| 可观测 | Micrometer + OpenTelemetry | - | 对接 Prometheus / Grafana / Tempo |
| 文档 | springdoc-openapi | 2.x | Swagger UI |

> **默认模型说明**：作为 AI 应用底座，默认接入 Anthropic Claude，模型 ID 使用 `claude-opus-4-8`（最强通用模型）；轻量场景可切 `claude-haiku-4-5`，均通过配置切换。框架对 Provider 做了抽象，不绑定单一厂商。

---

## 3. 整体架构

### 3.1 分层架构

```
┌─────────────────────────────────────────────────────────────┐
│                     接入层 (Adapter)                          │
│   REST API  │  SSE/流式  │  WebSocket  │  内部 RPC            │
├─────────────────────────────────────────────────────────────┤
│                   编排层 (Orchestration)                     │
│   AgentRouter │ Supervisor │ Workflow │ 会话/上下文管理       │
├─────────────────────────────────────────────────────────────┤
│                    能力层 (Capability)                       │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│  │  Model   │ │  Tools   │ │  Memory  │ │   RAG    │        │
│  │ Provider │ │ Registry │ │  Store   │ │ Pipeline │        │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘        │
├─────────────────────────────────────────────────────────────┤
│                   基础设施层 (Infra)                          │
│  向量库 │ 关系库 │ Redis │ 可观测 │ 配置中心 │ 鉴权/多租户    │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 核心运行流程（一次 Agent 调用）

```
用户请求
  │
  ▼
[接入层] 鉴权 / 限流 / 参数校验 / 多租户上下文注入
  │
  ▼
[编排层] 选择 Agent (Router) → 加载会话记忆 (ChatMemory)
  │
  ▼
[RAG] 若开启知识库：Query 改写 → 向量检索 → 重排 → 注入 Prompt
  │
  ▼
[Model] 调用 LLM (LangChain4j AiServices)
  │           │
  │           ▼ (若模型请求工具)
  │      [Tools] 工具调用 → 执行 → 结果回填 → 再次调用模型（Loop）
  │
  ▼
[输出] 流式/非流式返回 → 落库审计 → Token/成本统计
```

---

## 4. 核心模块设计

### 4.1 Model Provider（模型抽象层）

**职责**：屏蔽不同 LLM 厂商差异，统一对外提供 `ChatModel` / `StreamingChatModel`。

- 基于 LangChain4j 的 `ChatModel` 与 `StreamingChatModel` 接口。
- 默认实现：`AnthropicChatModel`（`langchain4j-anthropic`）。
- 通过 Spring `@ConfigurationProperties` + 工厂模式按 `provider` 配置动态装配。

**配置示例（`application.yml`）**：
```yaml
agent:
  model:
    provider: anthropic            # anthropic | openai | local ...
    anthropic:
      api-key: ${ANTHROPIC_API_KEY}
      model-name: claude-opus-4-8  # 默认最强模型；轻量场景可用 claude-haiku-4-5
      max-tokens: 16000            # 非流式建议 16k；流式可放大到 64k
      thinking:
        enabled: true              # 复杂推理/Agent 场景开启扩展思考
      timeout: 120s
    routing:                       # 按场景路由不同模型
      - scene: simple-qa
        model-name: claude-haiku-4-5
      - scene: deep-reasoning
        model-name: claude-opus-4-8
```

**设计要点**：
- **模型路由**：支持按"场景标签 / 租户 / 成本预算"路由到不同模型（如简单问答走 Haiku，复杂推理走 Opus）。
- **流式优先**：`max_tokens` 较大或长输出时强制走流式，避免 HTTP 超时。
- **扩展思考（Thinking）**：Agent / 复杂推理场景默认开启，提升规划与工具调用质量。
- **降级**：主模型不可用时，可配置 fallback 模型（如 Opus → Haiku）。

### 4.2 Agent 定义与编排

#### 4.2.1 声明式 Agent（推荐方式）
基于 LangChain4j `AiServices`，业务方只需定义接口：

```java
public interface CustomerServiceAgent {

    @SystemMessage("""
        你是企业客服助手。基于知识库回答用户问题，
        无法确定时调用工单工具，不要编造信息。
        """)
    TokenStream chat(@MemoryId String sessionId, @UserMessage String message);
}
```

框架通过 `AgentFactory` 在启动时把模型、记忆、工具、RAG 织入该接口的代理实现。

#### 4.2.2 框架统一抽象
为支持多 Agent 协作与统一治理，框架在 `AiServices` 之上封装核心抽象：

```java
public interface Agent {
    String name();
    AgentResponse invoke(AgentRequest request);          // 非流式
    Flux<AgentChunk> stream(AgentRequest request);       // 流式
    AgentMetadata metadata();                            // 工具、模型、能力声明
}
```

#### 4.2.3 多 Agent 编排模式
| 模式 | 说明 | 适用场景 |
|---|---|---|
| **Single** | 单 Agent + 工具 | 大部分业务 |
| **Router** | 根据意图把请求路由到不同专家 Agent | 多领域客服 |
| **Supervisor** | 主 Agent 调度多个子 Agent 并汇总 | 复杂任务分解 |
| **Sequential** | 流水线串联（如：检索→分析→生成） | 报告生成 |

> **协作即工具**：子 Agent 对主 Agent 暴露为「工具」，复用统一的工具调用循环，降低实现复杂度。

### 4.3 Tools（工具注册与调用）

**职责**：让 Agent 能调用外部能力（DB 查询、HTTP API、内部 RPC、计算等）。

- 基于 LangChain4j `@Tool` 注解 + 自定义 `ToolProvider`。
- 提供 **工具注册中心 `ToolRegistry`**：支持按 Agent / 租户 动态启用工具集。

```java
@Component
public class OrderTools {

    @Tool("根据订单号查询订单状态")
    public OrderStatus queryOrder(@P("订单号") String orderNo) {
        return orderService.getStatus(orderNo);
    }
}
```

**设计要点**：
- **权限与审批**：高危工具（如退款、删除）支持「人工确认（human-in-the-loop）」拦截。
- **超时与隔离**：工具执行使用独立线程池 + 超时熔断，避免拖垮主流程。
- **可观测**：每次工具调用记录入参、出参、耗时、成功率。
- **输入安全**：工具入参由框架做基础校验，结果以 `json.loads` 等方式安全解析，不做裸字符串匹配。

### 4.4 Memory（记忆管理）

**职责**：维护多轮会话上下文。

- 基于 LangChain4j `ChatMemory` / `ChatMemoryProvider`。
- 默认策略：`MessageWindowChatMemory`（滑动窗口）。
- 持久化：会话记忆存 Redis（短期）+ PostgreSQL（长期归档）。

| 策略 | 实现 | 说明 |
|---|---|---|
| 窗口记忆 | `MessageWindowChatMemory` | 保留最近 N 条 |
| Token 记忆 | `TokenWindowChatMemory` | 按 Token 上限裁剪 |
| 摘要记忆 | 自定义 | 超长会话自动摘要压缩 |

**设计要点**：
- `@MemoryId` 绑定 `sessionId`，支持多租户隔离。
- 长会话采用「摘要 + 窗口」混合策略控制上下文长度与成本。

### 4.5 RAG（检索增强）

**职责**：把企业私有知识注入到 Prompt，提升回答准确性。

基于 LangChain4j RAG 组件：
```
文档 → 解析(Parser) → 切分(Splitter) → 向量化(EmbeddingModel)
     → 存储(EmbeddingStore)
查询 → Query改写 → 向量检索(ContentRetriever) → 重排(ReRank)
     → RetrievalAugmentor 注入 Prompt
```

| 阶段 | 组件 | 默认实现 |
|---|---|---|
| 文档解析 | `DocumentParser` | PDF / Word / Markdown / HTML |
| 切分 | `DocumentSplitter` | 递归切分 + 重叠 |
| 向量化 | `EmbeddingModel` | 可配置（厂商 Embedding / 本地模型） |
| 存储 | `EmbeddingStore` | PGVector（默认） |
| 检索 | `ContentRetriever` | 向量 + 元数据过滤 |
| 增强 | `RetrievalAugmentor` | Query 路由 / 多检索源融合 |

**设计要点**：
- **知识库隔离**：按租户 / 业务域划分 namespace。
- **混合检索**：向量 + 关键词（BM25）混合召回，提高准确率。
- **离线管道**：文档导入做成独立异步任务（MQ + 批处理），与在线查询解耦。

---

## 5. 工程结构（Maven 多模块）

```
agent-framework/
├── pom.xml                          # 聚合 + 依赖管理 (BOM)
├── agent-core/                      # 核心抽象：Agent/Tool/Memory/Model 接口
├── agent-model/                     # 模型 Provider 实现 (Anthropic/OpenAI...)
├── agent-tools/                     # 工具注册中心 + 内置工具
├── agent-memory/                    # 记忆策略 + 持久化
├── agent-rag/                       # RAG 管道
├── agent-orchestration/            # 多 Agent 编排 (Router/Supervisor)
├── agent-spring-boot-starter/      # 自动装配，业务方一键引入
├── agent-observability/            # 指标/链路/成本统计
├── agent-server/                    # 可独立部署的服务（REST/SSE）
└── agent-samples/                   # 示例：客服 Agent / RAG 问答
```

> **核心交付物是 `agent-spring-boot-starter`**：业务方引入后，通过注解 + 配置即可获得完整 Agent 能力。

---

## 6. 对外 API 设计

### 6.1 流式对话（SSE）
```
POST /api/v1/agents/{agentName}/chat/stream
Content-Type: application/json
Accept: text/event-stream

{
  "sessionId": "user-123-session-1",
  "message": "帮我查一下订单 NO12345 的状态",
  "metadata": { "tenantId": "t-001", "scene": "customer-service" }
}

→ SSE 流：
event: token   data: {"text":"正在"}
event: tool    data: {"name":"queryOrder","status":"running"}
event: token   data: {"text":"您的订单已发货"}
event: done    data: {"usage":{"inputTokens":1200,"outputTokens":80},"cost":0.0042}
```

### 6.2 非流式对话
```
POST /api/v1/agents/{agentName}/chat
→ { "reply": "...", "usage": {...}, "traceId": "..." }
```

### 6.3 知识库管理
```
POST   /api/v1/knowledge/{namespace}/documents   # 上传文档（异步入库）
DELETE /api/v1/knowledge/{namespace}/documents/{id}
GET    /api/v1/knowledge/{namespace}/search       # 调试检索效果
```

---

## 7. 横切关注点

### 7.1 可观测性
- **Token / 成本统计**：每次调用记录 input/output/cache token 与折算成本，按租户/Agent 聚合。
- **链路追踪**：OpenTelemetry 串联「请求 → RAG → 模型 → 工具」全链路。
- **指标**：QPS、P99 延迟、工具成功率、模型错误率（429/5xx）、降级次数。

### 7.2 稳定性
| 机制 | 说明 |
|---|---|
| 限流 | 按租户 / API Key 令牌桶限流 |
| 超时 | 模型、工具、RAG 各自独立超时 |
| 重试 | 对 429 / 5xx 指数退避重试（SDK 自带 + 业务层兜底） |
| 降级 | 主模型不可用 → fallback 模型；RAG 失败 → 退化为纯模型回答 |
| 熔断 | 工具/下游异常熔断，保护主流程 |

### 7.3 安全与多租户
- **鉴权**：API Key / OAuth2，网关层校验。
- **多租户隔离**：`tenantId` 贯穿记忆、知识库、配置、审计。
- **密钥管理**：模型 API Key 走配置中心 / KMS，不落代码。
- **Prompt 注入防护**：用户输入与系统指令隔离；高危工具人工确认。
- **审计**：所有对话、工具调用全量落库，满足合规追溯。

---

## 8. 关键技术决策（待评审确认）

| # | 决策点 | 建议方案 | 备选 |
|---|---|---|---|
| 1 | JDK 版本 | Java 21（虚拟线程） | Java 17 |
| 2 | Web 模型 | WebFlux（流式友好） | Spring MVC + SSE |
| 3 | 默认模型 | Claude `claude-opus-4-8` | OpenAI / 本地模型 |
| 4 | 向量库 | PGVector（与业务库共用） | Milvus / Redis |
| 5 | 编排方式 | 代码/配置声明式 | 可视化工作流引擎 |

---

## 9. 里程碑规划

| 阶段 | 目标 | 产出 |
|---|---|---|
| **M1 底座** | Model 抽象 + 单 Agent + 工具调用 + Starter | 可跑通的最小闭环 |
| **M2 记忆+流式** | ChatMemory + SSE 流式 + 会话持久化 | 多轮对话能力 |
| **M3 RAG** | 文档入库 + 向量检索 + 增强 | 知识库问答 |
| **M4 编排** | Router / Supervisor 多 Agent | 复杂任务协作 |
| **M5 生产化** | 可观测 + 限流降级 + 多租户 + 审计 | 生产可用 |

---

## 10. 附录：核心依赖（示意）

```xml
<!-- LangChain4j BOM 统一版本 -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-bom</artifactId>
    <version>${langchain4j.version}</version>
    <type>pom</type>
    <scope>import</scope>
</dependency>

<!-- 核心 + Spring Boot Starter + Anthropic Provider + PGVector -->
<dependency><groupId>dev.langchain4j</groupId><artifactId>langchain4j</artifactId></dependency>
<dependency><groupId>dev.langchain4j</groupId><artifactId>langchain4j-spring-boot-starter</artifactId></dependency>
<dependency><groupId>dev.langchain4j</groupId><artifactId>langchain4j-anthropic</artifactId></dependency>
<dependency><groupId>dev.langchain4j</groupId><artifactId>langchain4j-pgvector</artifactId></dependency>
```

> 注：具体 artifactId 与版本以引入时 LangChain4j 最新 GA 版本为准，建议通过 `langchain4j-bom` 统一管理。

---

*本文档为设计草案，欢迎评审反馈。确认方向后将进入工程脚手架与 M1 编码阶段。*
