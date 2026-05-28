# MCP（Model Context Protocol）与外部 API 集成

> 讲解 MCP 是什么、解决什么问题、由什么构成、与本项目调用博查等外部 API 有何关系，以及面试时的参考应答。

---

## 一、先认清现状：本项目的 API 集成模式

在讲 MCP 之前，先看本项目的**当前做法**。以博查（Bocha）搜索 API 为例，它在项目中至少被 **4 个不同文件**各自集成了一遍：

| 集成位置 | 文件 | 调用方式 |
|---------|------|---------|
| DeepResearch V2 Scout | [scout.py#L1057-L1120](file:///e:/OneDrive/coding_studying/LLM/S4项目/industry_information_assistant/backend/app/service/deep_research_v2/agents/scout.py#L1057-L1120) | `requests.post` + `asyncio.to_thread` 包装 |
| 资讯采集服务 | [news_collection_service.py#L36-L99](file:///e:/OneDrive/coding_studying/LLM/S4项目/industry_information_assistant/backend/app/service/news_collection_service.py#L36-L99) | `httpx.AsyncClient().post` |
| 旧版研究 Agent | [dr_g.py#L733-L766](file:///e:/OneDrive/coding_studying/LLM/S4项目/industry_information_assistant/backend/app/service/dr_g.py#L733-L766) | `requests.post`（同步） |
| 工具执行器 | [tool_executor.py#L168-L211](file:///e:/OneDrive/coding_studying/LLM/S4项目/industry_information_assistant/backend/app/service/tool_executor.py#L168-L211) | `requests.post`（同步） |

每个位置都是**把同一套逻辑抄了一遍**：

```python
# 模式：每个文件都 hardcode 了 URL、headers、payload 格式、响应解析
url = "https://api.bocha.cn/v1/web-search"        # ← 硬编码的 URL
headers = {'Authorization': f'Bearer {api_key}'}    # ← 硬编码的认证方式  
payload = {"query": query, "count": count, ...}     # ← 硬编码的请求格式
response = requests.post(url, headers=headers, json=payload)
data = response.json()
webpages = data.get('data', {}).get('webPages', {}).get('value', [])  # ← 硬编码的响应解析
```

**这种模式的问题**（MCP 要解决的正是这个）：

```
                    ┌─────────────────────┐
                    │    Bocha 搜索 API    │
                    │   (外部服务)         │
                    └─────────┬───────────┘
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
     ┌────▼─────┐     ┌──────▼──────┐     ┌──────▼──────┐
     │ scout.py │     │ dr_g.py     │     │ tool_exec.. │
     │ 50行代码  │     │ 33行代码     │     │ 43行代码     │
     │ 重复逻辑  │     │ 重复逻辑     │     │ 重复逻辑     │
     └──────────┘     └─────────────┘     └─────────────┘

问题：
🔴 4个文件各自 hardcode URL、认证、请求/响应格式
🔴 Bocha 换域名 → 要改4个文件
🔴 想换用 Serper 搜索引擎 → 每个文件都得重写集成代码
🔴 LLM 无法"发现"有哪些工具可用——工具列表也是 hardcode 在代码里的
```

---

## 二、MCP 是什么——USB-C 类比

**MCP（Model Context Protocol）** 是 Anthropic 于 2024 年底推出的一种**开放协议**，用于标准化 LLM 应用与外部工具、数据源之间的连接方式。

对它最直观的理解是 **USB-C 类比**：

| USB-C 标准化之前 | USB-C 标准化之后 |
|-----------------|-----------------|
| 每个设备有自己的接口：Micro-USB、Lightning、DC圆口、30-pin… | 所有设备统一用 USB-C |
| 买新设备 = 买新线 | 一根线通用 |
| 厂商各自定义协议 | 行业统一标准 |

| MCP 标准化之前（你的项目现状） | MCP 标准化之后（趋势） |
|---------------------------|---------------------|
| 每个外部工具都 hardcode 集成代码：Bocha 搜素一套、81API 招投标一套、Milvus 搜素一套 | 所有工具统一通过 MCP 协议暴露 |
| 换一个 LLM 框架/应用，工具集成代码全部重写 | 工具提供方实现一次 MCP Server，任何 MCP Client 都能用 |
| LLM 不知道有哪些工具，工具列表需要代码中手动配置 | LLM 通过 MCP 自动发现工具列表和能力描述 |

---

## 三、MCP 的架构组成

MCP 设计为 **Client-Server 架构**：

```
┌──────────────────────────────────────────────────────────┐
│                   MCP Client（你的应用）                    │
│                                                          │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐           │
│  │ LLM应用   │    │ IDE 插件  │    │ Agent框架 │           │
│  │ (DeepR.) │    │ (Trae)   │    │ (LangGraph│           │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘           │
│       │               │               │                  │
│       └───────────────┼───────────────┘                  │
│                       │ MCP 协议层                        │
│              ┌────────▼────────┐                         │
│              │  MCP Client SDK │                         │
│              │  - 连接管理      │                         │
│              │  - 工具发现      │                         │
│              │  - 调用路由      │                         │
│              └────────┬────────┘                         │
└───────────────────────┼──────────────────────────────────┘
                        │ JSON-RPC 2.0 over stdio/HTTP/SSE
        ┌───────────────┼───────────────┐
        │               │               │
┌───────▼──────┐ ┌──────▼──────┐ ┌──────▼──────┐
│ MCP Server A │ │ MCP Server B│ │ MCP Server C│
│ (Bocha搜索)   │ │ (PostgreSQL)│ │ (文件系统)   │
│              │ │             │ │             │
│ 暴露工具:     │ │ 暴露工具:    │ │ 暴露工具:    │
│ - web_search │ │ - query     │ │ - read_file │
│ - news_search│ │ - list_tables│ │ - write_file│
└──────────────┘ └─────────────┘ └─────────────┘
```

### 三大核心组件

| 组件 | 角色 | 类比 |
|------|------|------|
| **MCP Host** | 发起连接的应用程序（你的 FastAPI 后端、Claude Desktop、VS Code 插件） | 笔记本电脑 |
| **MCP Client** | 与 MCP Server 建立 1:1 连接的协议客户端，负责发现工具、发起调用 | USB-C 接口芯片 |
| **MCP Server** | 暴露特定能力的服务端，如"博查搜索 Server"、"PostgreSQL Server" | USB-C 外设（U盘、显示器…） |

### 通信协议

MCP 基于 **JSON-RPC 2.0**（与你的 SSE 流式输出类似的思想，但更标准化），支持三种传输方式：

| 传输方式 | 适用场景 |
|---------|---------|
| **stdio** | 本地进程间通信，MCP Server 作为子进程运行 |
| **HTTP + SSE** | 远程服务，支持流式输出（你已经在用 SSE） |
| **WebSocket** | 需要双向实时通信的场景 |

### MCP Server 暴露的三类能力

| 能力 | 说明 | 本项目对应示例 |
|------|------|--------------|
| **Tools** | LLM 可调用的工具函数，带参数 schema 和描述 | `web_search(query, count)` |
| **Resources** | LLM 可读取的结构化数据，用 URI 标识 | `bocha://search/history?query=新能源` |
| **Prompts** | 预定义的提示词模板，LLM 可直接使用 | "深度研究分析模板" |

其中 **Tools** 是最核心的能力——MCP Server 告诉 Client："我有这些工具（名称+参数描述），LLM 可以决定何时调用哪个"。

---

## 四、与 Function Calling 的关系——MCP 解决的是"上一层"的问题

这个问题经常被面试官追问，所以单独讲清楚：

```
┌─────────────────────────────────────────────────────┐
│                    层次关系                          │
│                                                     │
│  MCP（协议层）── "如何连接和发现工具"                   │
│       │                                             │
│       ▼                                             │
│  Function Calling（调用层）── "如何让 LLM 决定调用哪个工具" │
│       │                                             │
│       ▼                                             │
│  HTTP/gRPC（传输层）── "如何实际发送请求获取数据"         │
└─────────────────────────────────────────────────────┘
```

| 概念 | 解决的问题 | 标准化程度 |
|------|-----------|-----------|
| **MCP** | 工具提供方如何**发布**工具、LLM 应用如何**发现**工具、如何统一**连接** | 协议标准（Anthropic 推动，社区采纳） |
| **Function Calling** | LLM 如何**决策**调用哪个工具、如何**格式化**调用参数 | 各大模型各自实现（OpenAI格式、Gemini格式、Claude格式不同） |
| **HTTP Request** | 如何**实际发送**网络请求、**解析**响应 | 已有成熟标准（HTTP、REST） |

**一句话总结**：Function Calling 解决"LLM 大脑怎么选工具"，MCP 解决"工具市场怎么标准化"。两者互补，不是替代关系。

在你的项目中：
- 你的 Agent（如 DeepScout）已经用 `asyncio.to_thread(requests.post, ...)` 实现了"调用工具"
- 但工具列表是 hardcode 的——`DeepScout.__init__` 里写死了用 Bocha 搜索，没有动态发现机制
- 如果用 MCP，就可以做到：Agent 启动时自动发现有哪些搜索服务可用（Bocha、Serper、Bing...），按需选择

---

## 五、本项目与 MCP 的关系——"有交集但不直接相关"

### 5.1 当前不是 MCP

你的项目**现在不是 MCP 架构**。当前是传统的"直接 HTTP 集成"模式——每个服务在自己的代码里 hardcode API 的 URL、认证、请求/响应格式。你的项目**直接调用 HTTP API**（博查、81API、DashScope），而不是通过 MCP 协议去发现和调用。

### 5.2 但具备了引入 MCP 的条件

你的项目有四个已有的基础，让引入 MCP 变得很自然：

| 已有基础 | 已具备的能力 | 与 MCP 的契合点 |
|---------|------------|---------------|
| Agent 架构（Scout/Wizard…） | 各 Agent 需要调用不同外部工具 | 每个 Agent 可以作为 MCP Client，调用不同的 MCP Server |
| 工具执行器（tool_executor.py） | 已有工具注册和调用机制 | 可以改造为 MCP Client，统一管理工具连接 |
| SSE 流式输出 | 已实现服务端推送 | MCP 的 HTTP+SSE 传输方式直接兼容 |
| 多搜索源（Bocha、Serper、Milvus） | 已有多种数据源接入 | 各自封装为 MCP Server 后，Agent 可以按语义动态选择 |

### 5.3 如果引入 MCP，你的项目会变成什么样

```
当前架构（无 MCP）：
  DeepScout._execute_search()
    → 直接 HTTP POST 到 api.bocha.cn
    → hardcode URL、认证、响应解析

引入 MCP 后：
  DeepScout._execute_search()
    → MCP Client 发现可用的搜索工具
    → 自动匹配：MCP Server: "bocha-search-server" 提供了 web_search(query, count)
    → JSON-RPC 调用 → MCP Server 代理 HTTP 请求 → 返回标准化结果
```

**带来的好处**：

| 好处 | 具体表现 |
|------|---------|
| **代码去重** | 4个文件中的 Bocha 集成代码去掉，统一为一个 MCP Server |
| **热切换搜索源** | Agent 不关心底层是 Bocha 还是 Serper，只需 `call_tool("web_search", ...)` |
| **工具自描述** | MCP Server 自带参数 schema，Agent 不需要 hardcode payload 格式 |
| **生态复用** | 可以直接用社区已有的 MCP Server（PostgreSQL、文件系统、Slack…） |
| **安全边界** | MCP Server 可以运行在独立进程/容器中，权限隔离更清晰 |

---

## 六、面试应对指南

### 6.1 如果被问"你了解 MCP 吗？你的项目跟 MCP 有关系吗？"

**推荐回答**：

> "了解。MCP 是 Anthropic 提出的开放协议，目标是做 LLM 应用与外部工具的'USB-C 接口'——让工具提供方实现一次 MCP Server，任何 MCP Client 都能调用。
>
> 我的项目当前不是 MCP 架构，而是传统直接 HTTP 集成模式——博查搜索、81API 招投标、Milvus 向量检索都是直接在代码里 hardcode URL 和认证方式调用的。
>
> 但我认为这个项目很适合引入 MCP。因为我们现在已经在多个文件里重复写了同一套 Bocha API 集成代码（scout.py、tool_executor.py、dr_g.py、news_collection_service.py），引入 MCP 后可以把搜索能力封装为 MCP Server，代码去重的同时获得热切换搜索源的能力。"

### 6.2 如果追问"MCP 和 Function Calling 有什么区别？"

> "两者是不同层次的东西。Function Calling 解决的是'LLM 怎么决定调用哪个工具'——这是模型推理层面的能力，而且各家实现还不同（OpenAI 是一套格式，Claude 是另一套）。MCP 解决的是'工具怎么被标准化地发布和发现'——这是架构/协议层面的标准。
>
> 举个例子：Function Calling 相当于我脑内决定'我要去查资料'，MCP 相当于图书馆有一个统一检索系统，让我不用记住每个资料室的门牌号。两者配合使用：MCP 负责连接和发现工具，Function Calling 负责 LLM 决策使用哪个工具。"

### 6.3 如果问"你的项目要不要引入 MCP？会怎么设计？"

> "如果引入，我会分三步走：
>
> **第一步：封装现有搜索源为 MCP Server。** 把 Bocha 搜索、81API 招投标、Milvus 向量检索各自封装成独立的 MCP Server。每个 Server 是一个独立进程，只暴露自己的 Tools（如 `web_search`、`search_bids`、`vector_search`）。
>
> **第二步：在 Agent 层增加 MCP Client。** 每个 Agent 启动时通过 MCP 协议自动发现可用的工具列表，而不是在 `__init__` 里 hardcode。比如 DeepScout 可以同时发现 Bocha 搜索和 Serper 搜索两个 Server，根据 API 配额和延迟自动选择。
>
> **第三步：利用 MCP 生态。** 引入社区已有的 MCP Server——比如 PostgreSQL MCP Server 可以直接替代现在 checkpoint_service 里的原始 SQL 操作；文件系统 MCP Server 可以统一管理图表文件存储。
>
> 但我会保留当前的直接集成作为 fallback——MCP 是加分项，不应该成为单点依赖。核心路径（研究流程）可以继续用直接集成保证稳定性。"

### 6.4 如果问"MCP 有什么局限？"

展示批判性思维很重要：

> "MCP 目前的局限有几点：
> - **协议还在早期**，Anthropic 2024年11月才公布，生态还不够成熟，很多 API 还没有官方 MCP Server
> - **增加了架构复杂度**——引入 MCP 意味着多了连接管理、进程管理、协议序列化的开销，对简单场景可能是 over-engineering
> - **调试困难**——直接 HTTP 调用出问题可以看请求/响应日志；通过 MCP Server 代理后多了一层，问题定位没那么直观
> - **性能开销**——JSON-RPC 序列化 + 进程间通信有额外延迟，对实时性要求高的场景需要评估
>
> 所以我的策略是：**核心路径保留直接集成**（保证稳定性和性能），**外围能力和工具生态用 MCP**（获得灵活性和可扩展性）。"

### 6.5 速记卡

| 面试问题 | 核心回答关键词 |
|---------|-------------|
| MCP 是什么？ | USB-C 类比：标准化工具连接协议，Client-Server架构，JSON-RPC通信 |
| MCP 由什么构成？ | Host + Client + Server，三大能力：Tools/Resources/Prompts |
| 和 Function Calling 的区别？ | 不同层次：FC = LLM决策层，MCP = 工具连接层 |
| 你的项目用了 MCP 吗？ | 没用，是直接 HTTP 集成，Bocha 代码在4个文件里重复了 |
| 为什么要引入 MCP？ | 代码去重、热切换搜索源、工具自描述、生态复用 |
| MCP 的局限？ | 协议早期、增加复杂度、调试难、性能开销 |

---

## 附录：关键代码位置速查

| 组件 | 文件 | 行号 | 说明 |
|------|------|------|------|
| DeepScout Bocha 集成 | [scout.py](file:///e:/OneDrive/coding_studying/LLM/S4项目/industry_information_assistant/backend/app/service/deep_research_v2/agents/scout.py#L1057-L1120) | L1057-L1120 | `_execute_search()` |
| 资讯采集 Bocha 集成 | [news_collection_service.py](file:///e:/OneDrive/coding_studying/LLM/S4项目/industry_information_assistant/backend/app/service/news_collection_service.py#L36-L99) | L36-L99 | `_bocha_search()` |
| 旧版研究 Bocha 集成 | [dr_g.py](file:///e:/OneDrive/coding_studying/LLM/S4项目/industry_information_assistant/backend/app/service/dr_g.py#L733-L766) | L733-L766 | `websearch()` |
| 工具执行器 Bocha 集成 | [tool_executor.py](file:///e:/OneDrive/coding_studying/LLM/S4项目/industry_information_assistant/backend/app/service/tool_executor.py#L168-L211) | L168-L211 | `_websearch_sync()` |
| 81API 招投标集成 | [bidding_service.py](file:///e:/OneDrive/coding_studying/LLM/S4项目/industry_information_assistant/backend/app/service/bidding_service.py#L204-L253) | L204-L253 | `_search()` + httpx |
| Serper 搜索集成 | [web_search_service.py](file:///e:/OneDrive/coding_studying/LLM/S4项目/industry_information_assistant/backend/app/service/web_search_service.py#L28-L71) | L28-L71 | `search()` |
| SSE 流式输出（与MCP兼容） | [graph.py](file:///e:/OneDrive/coding_studying/LLM/S4项目/industry_information_assistant/backend/app/service/deep_research_v2/graph.py) | 贯穿 | `_run_simplified()` 的 SSE yield |
