# AI 爆款文章创作器 (AI Passage Creator) Code Wiki

## 1. 项目整体架构 (Overall Architecture)

本项目是一个基于多智能体(Multi-Agent)协作的智能图文创作平台。通过5个核心智能体自动完成从选题、大纲、正文到配图的全流程图文创作，并支持用户在不同阶段介入（如修改标题、大纲等）。

项目采用了**多语言后端实现**的架构设计，前端由 Vue 3 构建，后端分别提供了 Java (Spring Boot)、Go 和 Python (FastAPI) 三种等效的实现方案，通过相同规范的 RESTful API 和 SSE (Server-Sent Events) 与前端进行通信。

### 核心工作流
1. **选题阶段**：用户输入主题，Agent 生成 3-5 个标题方案。
2. **大纲阶段**：用户选择标题，Agent 流式生成大纲，用户可手动或让 AI 优化大纲。
3. **正文阶段**：Agent 根据大纲流式生成正文，并触发配图分析 Agent。
4. **配图与合成**：并行生成配图，并将图片插入正文，最终完成图文创作。

## 2. 主要模块职责 (Main Module Responsibilities)

### 前端模块 (`frontend/`)
- `src/api/`: 封装后端接口请求，包含文章、支付、统计、用户等控制器接口。
- `src/pages/`: 视图层，包括首页、VIP页、登录注册、管理后台、以及文章创作多阶段页面（选题、大纲、生成中等）。
- `src/components/`: 页面复用的组件（如全局头部/尾部、状态徽章等）。
- `src/stores/`: Pinia 状态管理，如登录用户信息。
- `src/utils/`: 工具类，包括 SSE 流式处理、Markdown 渲染、权限校验等。

### 后端通用分层架构
三种后端语言（Java、Go、Python）均采用了类似的分层架构设计：
- **Agent 层 (`agent/`)**: 负责大语言模型交互、Prompt 构建、智能体编排与工作流管理。
- **Controller/Handler/Router 层**: 负责接收 HTTP 请求，参数校验，并返回标准格式响应。
- **Service 层 (`service/`)**: 核心业务逻辑处理，如用户管理、文章状态流转、配图策略选择。
- **Model/Entity/Schema 层**: 数据模型定义，包括 DTO、VO、数据库映射实体。
- **Mapper/Store/Database 层**: 数据持久化操作，与 MySQL 数据库交互。

## 3. 关键类与函数说明 (Key Classes & Functions)

以下以项目主要的 Java 后端（`src/main/java/com/yupi/template/`）为例进行说明，Go 和 Python 中有对应的等效实现：

### 智能体与编排
- **`ArticleAgentOrchestrator`**: 智能体编排核心类，基于 StateGraph 将多个 Agent 节点连接成工作流。
- **`TitleGeneratorAgent`**: 标题生成智能体，负责生成候选标题。
- **`OutlineGeneratorAgent`**: 大纲生成智能体，生成并流式输出 Markdown 格式大纲。
- **`ContentGeneratorAgent`**: 正文生成智能体，根据大纲生成详细内容。
- **`ImageAnalyzerAgent`**: 配图分析智能体，分析正文提取配图关键词和需求。
- **`ContentMergerAgent`**: 内容合成智能体，负责将配图 URL 插入到最终的 Markdown 文本中。

### 核心业务服务
- **`ArticleAgentService`**: 文章智能体服务，串联用户操作与 Agent 执行，处理不同阶段的流式输出请求。
- **`SseEmitterManager` (或 `sse_manager`)**: 管理 SSE 连接，负责向前端实时推送流式生成过程与状态变更。

### 配图策略模式 (Image Strategy)
- **`ImageServiceStrategy`**: 策略上下文，根据文章设置的 `ImageMethodEnum` 选择具体的配图服务。
- **具体配图实现类**:
  - `PexelsService`: 高质量图库检索。
  - `MermaidService`: 流程图/架构图生成。
  - `IconifyService`: 图标库检索。
  - `NanoBananaService`: Gemini AI 生图（VIP功能）。
  - `EmojiPackService`: 表情包搜索。
  - `SvgDiagramService`: AI 概念示意图。

## 4. 依赖关系 (Dependencies)

### 前端技术栈
- **核心**: Vue 3.5, TypeScript 5.8, Vite 7.0
- **路由与状态**: Vue Router 4.5, Pinia 3.0
- **UI 与可视化**: Ant Design Vue 4.2, ECharts 6.0
- **其他**: Axios (HTTP), marked (Markdown渲染), dayjs

### 后端技术栈 (多语言)
- **Java**: Spring Boot 3.5.9, Spring AI Alibaba 1.1.0, MyBatis-Flex, Redisson
- **Go**: Gin 1.11, GORM, LangChainGo, Go GenAI SDK
- **Python**: FastAPI 0.115, SQLAlchemy, Pydantic, OpenAI SDK, Google GenAI SDK
- **通用集成**: Stripe (支付), 腾讯云 COS (对象存储)

### 基础设施
- **数据库**: MySQL 8.0 (持久化存储)
- **缓存与队列**: Redis 7.x (状态缓存与分布式锁)

## 5. 项目运行方式 (How to Run)

### 环境准备
- 需要安装 MySQL 8.0+ 和 Redis 7.x。
- 导入数据库：执行 `sql/create_table.sql` 等脚本初始化数据表。
- 复制 `.env.example` 或 `application-local.yml.example`，填入必填的 API Key（如 DASHSCOPE_API_KEY, PEXELS_API_KEY）。

### 一键部署 (推荐)
项目提供了 Docker Compose 支持，可一键启动所有服务（包含数据库、前端、默认后端）：
```bash
# 复制并配置环境变量
cp .env.example .env
# 启动所有服务
docker compose up -d --build
# 或使用提供的脚本
./start.sh
```

### 本地开发启动
**前端启动**:
```bash
cd frontend
npm install
npm run dev
```
访问地址：http://localhost:5173

**后端启动 (可任选其一)**:
- **Java**: `mvn spring-boot:run` (端口: 8123)
- **Go**: `go run cmd/server/main.go` (端口: 8123)
- **Python**: `uvicorn app.main:app --reload` 或 `fastapi dev` (端口: 8123)
```
