# SmartDesk

SmartDesk 是一个基于 Python（>= 3.12）构建的企业级智能客服 Agent 系统。围绕电商客服高频场景（订单物流查询、售后政策问答、确定性退款审批、工单跟进与知识自进化），融合 **企业级混合检索 RAG**、**Workflow + ReAct 混合状态图编排**、**MCP 外部业务工具生态** 与 **Langfuse 全链路可观测性及数据飞轮**。

## 架构概览

```mermaid
flowchart TB
    UI["Web 交互与管理后台 (聊天页 / 知识库 / RAG 评估 / 飞轮待审 / 观测与成本)"]
    API["FastAPI 服务层 (SSE 流式对话 / 动作确认 / 后台管理 API)"]
    Graph["LangGraph 状态图编排层 (指代消解 -> 意图分流 -> 强制检索与证据闸 -> 主力 ReAct / 退款子流程)"]
    RAG["企业级混合检索 RAG (Markdown 结构化切块 / MySQL+Milvus 双写 / Dense+BM25+RRF / Rerank)"]
    Tools["统一工具执行层 (内置 @tool + MCP Streamable HTTP 物流/售后 Server + 超时重试审计)"]
    Obs["可观测性与数据飞轮 (Langfuse 全链路 Trace / 按意图成本统计 / 低置信度池 -> 审核回流)"]

    UI <--> API
    API <--> Graph
    Graph --> RAG
    Graph --> Tools
    Graph -.-> Obs
    Obs -.-> RAG
```

## 核心设计亮点

### 1. 企业级混合检索 RAG 与评估体系
- **结构化切块与双写治理**：支持 Markdown 按标题层级与父子上下文切块、语义去重与历史对话问答挖掘；MySQL 作为元数据与正文权威源、Milvus Standalone 作为向量与全文索引，通过增量更新机制保证知识库一致性。
- **双路混合召回 + RRF + 重排**：结合 `bge-m3` 稠密向量检索与 Milvus 原生 BM25 全文检索，利用多路子查询拆解、RRF（倒数排名融合）与 `bge-reranker-v2-m3` 交叉编码精排，有效解决口语同义词与精确型号/规则词的召回难题。
- **生成前证据闸与量化评估**：在 LLM 生成前基于校准后的重排置信度阈值与语义自评进行双重拦截拒答，配合型号正则机械校验杜绝编号幻觉；内置 5 桶 300 题四策略评测体系（纯向量 / BM25 / 混合 RRF / 混合+重排），上线管线实测 Recall@5 达 **0.98**、MRR 达 **0.89**（型号桶 **1.00**、口语桶 **0.97**）、Faithfulness **99.6%**、库外拒答率 **100%**。

### 2. Workflow + Agent 混合状态图编排
- **确定性流程兜底 + 动态推理**：基于 LangGraph 构建混合状态图，前置节点依次完成多轮指代消解、九分类意图识别与分流路由；闲聊/投诉/未知意图走低成本确定性分支，业务问题先过强制检索与证据闸再交由主力 ReAct Agent 调度工具。
- **高风险动作人机协同（HITL）**：对退款、建工单等写操作采用 LangGraph `interrupt / resume` 机制与 SQLite Checkpointer 状态持久化，中断挂起等待用户显式确认后继续执行，并在服务端强制校验订单归属权。

### 3. 统一工具执行引擎与 MCP 生态接入
- **内置 + 外部双源发现**：通过统一工具注册表同时纳管进程内 `@tool` 工具与独立部署的业务 MCP Server（物流 `:8101`、售后 `:8102`，Streamable HTTP 传输）。
- **执行防护与审计**：统一封装超时隔离、只读工具幂等重试（写操作禁止自动重试）、异常信息归一化与 MySQL 工具调用审计日志。

### 4. 长会话上下文管理
- **滑窗 + 异步增量摘要**：采用“静态 System Prompt 前缀 + 异步压缩的历史摘要 + 最近 N 轮原文滑窗”的三段式上下文拼装，兼顾 Prompt Cache 命中率、事实保留与 Token 预算控制。

### 5. 全链路可观测性与数据飞轮闭环
- **非侵入式链路追踪**：通过 LangGraph 回调机制挂载自部署 Langfuse，自动记录每次请求的节点耗时、Token 消耗与按意图维度的成本账单；未配置时自动静默降级。
- **知识缺口自进化飞轮**：自动收集低置信度拒答、用户点踩与检索未命中问题进入待处理池，经 LLM 标准化去重归并后推送至人工审核后台，通过三道审核闸门后自动写回 MySQL 与 Milvus 完成知识闭环。

## 技术栈

- **后端与编排**：FastAPI、LangGraph、LangChain、Pydantic Settings
- **数据与检索**：SQLAlchemy（Async）、MySQL 8、Milvus Standalone（Dense + 原生 BM25）、SQLite Checkpointer
- **工具协议与观测**：MCP（Streamable HTTP）、Langfuse
- **模型直连配置**：聊天（`CHAT_*`）、嵌入（`EMBED_*`）、重排（`RERANK_*`）三组上游独立直连，通过 `.env` 无缝切换供应商与模型

## 目录结构

| 位置 | 说明 |
| --- | --- |
| `app/api/` | FastAPI 路由入口：流式对话、动作确认、知识库管理、飞轮复核、观测与评估 API |
| `app/graph/` | LangGraph 状态图：`state` 状态定义、`nodes` 执行节点、`routing` 分流路由、`build` 与 `runtime` |
| `app/core/` | 核心领域能力：LLM/Embedding/Rerank 客户端、混合检索、指代消解、意图识别、置信度闸、摘要、飞轮、可观测 |
| `app/kb/` | 知识库写入链路：文档切块、去重、MySQL + Milvus 双写、历史对话问答挖掘 |
| `app/tools/` | 工具系统：内置 `@tool`、MCP 客户端、工具注册表与统一执行引擎 |
| `app/db/` | SQLAlchemy 异步表模型与仓储层 |
| `app/static/` | Web 前端页面：聊天主界面与运营/评估/观测管理后台 |
| `mcp_servers/` | 独立进程业务 MCP Server（物流服务与售后服务） |
| `sql/` | 数据库 DDL 与测试种子数据，MySQL 容器首启按序自动初始化 |
| `scripts/` | 离线建库、向量化、多策略 RAG 评估、飞轮批处理与分类器脚本 |
| `tests/` | 单元测试与集成测试套件 |

## 快速开始

### 前置条件

- Python >= 3.12 与 [uv](https://docs.astral.sh/uv/)
- Docker / Docker Compose（运行 MySQL 8 与 Milvus Standalone）
- 聊天、嵌入与重排模型 API Key（详细排错可参考 [DEPLOY.md](DEPLOY.md)）

### 1. 安装依赖与配置环境变量

```bash
uv sync
cp .env.example .env
# 编辑 .env，填写 CHAT_* / EMBED_API_KEY / RERANK_API_KEY
```

### 2. 启动基础设施并初始化数据

```bash
docker compose up -d      # 启动 MySQL、Milvus、etcd、MinIO
make seed                 # 写入 FAQ 种子数据
make seed-conv            # 写入历史对话种子数据
make kb-build             # 文档切块落库 MySQL
make kb-vectorize         # 向量化并写入 Milvus
```

### 3. 启动服务

```bash
make dev                  # 拉起依赖服务、业务 MCP Server (:8101/:8102) 与应用 (:8000)
```

浏览器访问 <http://localhost:8000> 进入智能客服对话页，访问 <http://localhost:8000/admin> 进入运营与评测管理后台。

## 服务端口与页面

| 端口 / 路径 | 说明 |
| --- | --- |
| `:8000` | SmartDesk 主应用服务 |
| `:8101` / `:8102` | 业务 MCP Server（物流 / 售后） |
| `:19530` | Milvus Standalone 向量与全文检索引擎 |
| `:3000` | 自部署 Langfuse 可观测平台（执行 `make langfuse-up` 启动） |
| `:8110` | ONNX 主题分类推理服务（可选，执行 `make classifier-up` 启动） |
| `/` | 客服流式聊天页 |
| `/admin` | 后台管理统一入口（含 `/kb`、`/rag-eval`、`/review`、`/observability`、`/topics`、`/acceptance`） |

## 测试与常用命令

```bash
make test                 # 运行单元测试（不调用真实外部模型）
make smoke-rag            # 验证 Milvus BM25 混合检索与 Rerank 接口
make eval-rag             # 运行四策略 RAG 对比评估
make flywheel             # 执行低置信度问题池归并与入队批处理
make help                 # 查看完整 Makefile 目标列表
```
