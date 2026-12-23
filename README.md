<div align="center">
  <img src="web/src/assets/svg/moderation-icon.svg" alt="ModerationSystem" width="120" />
  <h1>ModerationSystem</h1>
  <p><b>社交媒体内容审核 · AI 多模态审核 · 人工复核与申诉</b></p>
  <p>Spring Boot + MongoDB + Vue 3，让内容发布、自动审核与人工处理在同一个项目中协作。</p>
  <p>
    <a href="https://github.com/Len-QianYu/ModerationSystem/stargazers"><img src="https://img.shields.io/github/stars/Len-QianYu/ModerationSystem?style=flat-square" alt="GitHub stars" /></a>
    <a href="https://github.com/Len-QianYu/ModerationSystem/forks"><img src="https://img.shields.io/github/forks/Len-QianYu/ModerationSystem?style=flat-square" alt="GitHub forks" /></a>
    <img src="https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java 21" />
    <img src="https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot 3.5" />
    <img src="https://img.shields.io/badge/Vue-3-4FC08D?style=flat-square&amp;logo=vuedotjs&amp;logoColor=white" alt="Vue 3" />
    <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&amp;logo=mongodb&amp;logoColor=white" alt="MongoDB" />
  </p>
  <p>
    <a href="#introduction">项目简介</a> ·
    <a href="#features">核心功能</a> ·
    <a href="#architecture">系统架构</a> ·
    <a href="#quick-start">快速开始</a> ·
    <a href="#structure">项目结构</a> ·
    <a href="#documentation">文档导航</a>
  </p>
</div>

<a name="introduction"></a>

## 📖 项目简介

ModerationSystem 是一个基于 **Spring Boot + MongoDB 的社交媒体内容审核系统**，采用前后端分离架构，包含用户内容发布、文本 / 图片 / 视频自动审核、管理员人工复核、敏感词与审核规则管理，以及用户申诉处理。

用户可以发布作品、查看审核状态，并对被拒绝的作品提交申诉；管理员可以处理待审核与申诉内容、查询审核记录、维护敏感词库和用户信息。AI 审核通过 Spring AI 调用 Ollama 模型，结合敏感词规则与视频抽帧，为人工处理提供审核结果、理由和风险信息。

<a name="features"></a>

## ✨ 核心功能

| 模块 | 已实现能力 |
| --- | --- |
| 📝 文本审核 | 先匹配生效敏感词，再调用 AI 分析；返回审核结论、理由与风险等级 |
| 🖼️ 图片审核 | 上传图片并调用多模态模型，展示风险分数与审核说明 |
| 🎬 视频审核 | 按时间间隔抽帧、在线程池中并行审核图片，汇总逐帧结果与整体风险 |
| 📸 作品管理 | 发布内容、查看个人作品和审核状态、浏览已通过审核的作品 |
| 🧑‍💼 人工复核 | 待审核队列、人工通过或拒绝、复核理由与历史记录 |
| 📨 用户申诉 | 对被拒绝的作品提交申诉理由，进入人工队列再次处理 |
| 📚 规则管理 | 敏感词增删改查、风险等级与生效开关、审核配置与数据概览 |
| 💬 实时聊天 | 聊天历史、发送消息、Redis 发布订阅与 WebSocket 实时广播 |
| 👤 账号与界面 | 注册登录、JWT 身份认证、用户管理、个人资料、头像与背景上传、深色模式 |

### 审核流程

```mermaid
flowchart LR
    Submit[用户发布作品] --> Auto[自动审核]
    Auto --> Pass[审核通过]
    Auto --> Reject[审核拒绝]
    Auto --> Queue[需人工审核]
    Pass --> Publish[作品展示]
    Queue --> Manual[管理员人工复核]
    Manual --> Publish
    Manual --> Rejected[人工审核不通过]
    Reject --> Appeal[用户提交申诉]
    Rejected --> Appeal
    Appeal --> Review[管理员申诉复核]
    Review --> Publish
    Review --> AppealRejected[申诉驳回]
```

文本敏感词检查或 AI 调用异常时，会返回“需人工审核”。视频审核基于抽取的画面帧，默认间隔为 **2 秒**，最多提取 **50 帧**；单次请求会等待并行审核任务汇总结果。

## 🧭 功能体验

| 体验方向 | 操作入口 | 可以验证的流程 |
| --- | --- | --- |
| 内容发布 | 用户首页 `/`、个人中心 `/Personal` | 发布作品 → 查看自动审核状态 → 浏览已通过的作品 |
| AI 审核 | `/text`、`/image`、`/video` | 输入文本或上传文件 → 查看审核理由、风险等级或逐帧结果 |
| 人工处理 | `/queue`、`/record` | 查看待审核内容 → 通过或拒绝 → 查询处理记录 |
| 申诉复核 | 个人作品与管理员 `/queue` | 选择被拒绝作品 → 填写申诉理由 → 管理员再次审核 |
| 规则管理 | `/sensitive`、`/review-config`、`/list` | 维护敏感词 → 调整生效状态与审核配置 → 查看审核概览 |
| 实时交流 | `/chat` | 两个账号登录 → 发送消息 → 查看实时广播与历史记录 |

<a name="architecture"></a>

## 🏗️ 系统架构

```mermaid
flowchart LR
    Web["Vue 3<br/>用户端 / 管理端"]
    API["Java 21 · Spring Boot<br/>业务 API / JWT 认证"]
    AI["Spring AI<br/>文本 / 图片审核"]
    Video["JavaCV / FFmpeg<br/>视频抽帧 / 并行帧审核"]
    Model["Ollama<br/>本地或云端多模态模型"]
    DB[(MongoDB)]
    Redis[(Redis)]
    WS["WebSocket / STOMP<br/>实时消息广播"]
    Files[上传文件目录]

    Web -->|HTTP / Bearer JWT| API
    API -->|用户 / 作品 / 审核记录| DB
    API -->|敏感词缓存 / 消息发布订阅| Redis
    API --> AI
    API --> Video
    Video --> AI
    AI --> Model
    API -->|图片 / 视频 / 头像| Files
    Redis -->|消息订阅| WS
    WS -->|实时推送| Web
```

MongoDB 保存业务文档与审核记录；Redis 缓存敏感词查询结果，并通过发布订阅连接聊天消息与 WebSocket 广播。上传文件保存在可配置的本地目录，AI 模型地址和访问凭据配置在 Java 后端。

## 🧰 技术栈

| 层次 | 技术 |
| --- | --- |
| 前端 | Vue 3.5、JavaScript、Vite 7、Vue Router 4、Pinia 3 |
| 界面与可视化 | Element Plus、Tailwind CSS 4、ECharts 6、Sass |
| 后端 | Java 21、Spring Boot 3.5.11、Spring Security、JWT、Maven |
| AI 审核 | Spring AI 1.1.2、Ollama、支持图片输入的多模态模型 |
| 数据与缓存 | Spring Data MongoDB、Spring Cache、Redis |
| 视频与消息 | JavaCV 1.5.13 / FFmpeg、Spring 异步任务、WebSocket、STOMP |
| 基础测试 | Spring Boot Test、Vitest、Vue Test Utils |

<a name="quick-start"></a>

## 🚀 快速开始

### 1. 准备环境与代码

需要 **JDK 21、Node.js `^20.19.0 || >=22.12.0`、MongoDB、Redis**，以及可访问的 Ollama 服务。后端包含 Maven Wrapper，可使用它下载并运行 Maven。

以下命令以 Windows PowerShell 为例：

```powershell
git clone --branch delay https://github.com/Len-QianYu/ModerationSystem.git
cd ModerationSystem
```

### 2. 配置后端与模型

后端工程位于 **`demo/demo`**。基础配置见 [`application.properties`](demo/demo/src/main/resources/application.properties)。在同一资源目录新建本地配置 `application-local.properties`，覆盖数据库、Redis、文件目录和模型设置：

```properties
# 本机 MongoDB；启用认证时替换为自己的连接字符串
spring.data.mongodb.uri=mongodb://localhost:27017/content_moderation

# 本机 Redis；启用认证时填写自己的密码
spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.data.redis.password=

# 上传目录使用绝对路径，运行用户需要有写入权限
application.upload-root=${user.home}/moderation-system/uploads

# Ollama 云端服务：填写自己账号可用的模型名称
spring.ai.ollama.base-url=https://ollama.com
spring.ai.ollama.chat.options.model=qwen3.5:cloud
spring.ai.ollama.init.pull-model-strategy=never
ollama.auth.bearer-token=${OLLAMA_BEARER_TOKEN:}
```

使用云端模型时，在启动后端的终端设置自己的访问凭据：

```powershell
$env:OLLAMA_BEARER_TOKEN = "<你的 Ollama API Key>"
```

也可以使用本地 Ollama，先安装并启动服务、拉取模型：

```powershell
ollama pull qwen2.5vl:3b
```

然后将本地配置中的模型部分改为：

```properties
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5vl:3b
spring.ai.ollama.init.pull-model-strategy=never
ollama.auth.bearer-token=
```

图片与视频审核需要模型支持图片输入。模型名称以所用服务实际提供的模型为准；本地推理速度取决于模型大小和硬件配置。包含个人连接信息或密钥的本地配置请保留在开发环境。

### 3. 分别启动后端与前端

先启动 MongoDB、Redis 与所选模型服务，再打开两个终端，从仓库根目录进入对应工程。

**Java 后端**

```powershell
cd demo/demo
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=local"
```

**Vue 前端**

确认 [`web/.env`](web/.env) 中 `APP_BASE_URL` 指向后端：

```dotenv
APP_BASE_URL=http://localhost:8080
```

```powershell
cd web
npm ci
npm run dev
```

| 服务 | 默认地址 |
| --- | --- |
| 前端 | <http://localhost:5173>，实际端口以 Vite 输出为准 |
| 登录 / 注册 | <http://localhost:5173/login> / <http://localhost:5173/register> |
| Java API | <http://localhost:8080> |
| WebSocket | `ws://localhost:8080/ws` |
| 本地 Ollama | <http://localhost:11434> |

Linux / macOS 使用 `./mvnw spring-boot:run -Dspring-boot.run.profiles=local` 启动后端。首次运行时，Maven 会下载依赖，其中 JavaCV 包含视频处理所需的原生库。

### 4. 准备账号并体验审核

首次进入注册页创建账号，默认角色为 `user`。管理员体验需要 `admin` 角色；在自己的本地测试库中，可以用 `mongosh` 将已注册的测试账号设为管理员：

```javascript
use content_moderation
db.user.updateOne(
  { username: "<已注册的测试用户名>" },
  { $set: { role: "admin" } }
)
```

角色修改后重新登录。用户端可以发布作品、调用 AI 审核并提交申诉；管理员端可以维护敏感词、处理人工队列并查看审核记录。MongoDB 集合由应用写入数据时创建，账号和测试内容通过注册、发布及管理页面准备。

<a name="structure"></a>

## 📁 项目结构

```text
ModerationSystem/
├── README.md
├── demo/
│   ├── content_moderation.js         # MongoDB 辅助脚本
│   └── demo/                         # Spring Boot 后端工程
│       ├── pom.xml
│       ├── mvnw / mvnw.cmd
│       └── src/
│           ├── main/java/com/example/demo/
│           │   ├── configuration/    # 模型、缓存、上传与 WebSocket 配置
│           │   ├── controller/       # 业务与审核接口
│           │   ├── service/          # 自动审核、视频抽帧与业务服务
│           │   ├── entity/            # MongoDB 文档实体
│           │   ├── repository/        # 数据访问
│           │   └── security/          # 身份认证
│           ├── main/resources/        # 应用配置
│           └── test/                  # 后端基础测试
└── web/                              # Vue 前端工程
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── views/adminView/          # 审核、规则与用户管理
        ├── views/userView/           # 作品、个人中心与聊天室
        ├── components/               # 公共组件
        ├── router/                   # 页面路由
        ├── stores/                   # 用户与界面状态
        └── utils/                    # 请求封装与工具
```

<a name="documentation"></a>

## 📚 文档导航

| 入口 | 内容 |
| --- | --- |
| [后端依赖](demo/demo/pom.xml) | Java、Spring Boot、Spring AI 与 JavaCV 版本 |
| [后端基础配置](demo/demo/src/main/resources/application.properties) | 数据库、缓存、上传、模型与异步线程池配置 |
| [模型接入](demo/demo/src/main/java/com/example/demo/configuration/OllamaConfiguration.java) | Ollama 客户端与云端认证头 |
| [文本审核](demo/demo/src/main/java/com/example/demo/service/TextAutoService.java) | 敏感词预检查与 AI 审核结果解析 |
| [视频抽帧](demo/demo/src/main/java/com/example/demo/service/VideoFrameExtractorService.java) | 按时间间隔提取画面帧 |
| [视频审核](demo/demo/src/main/java/com/example/demo/controller/VideoModerationController.java) | 并行帧审核与视频结果汇总 |
| [人工复核](demo/demo/src/main/java/com/example/demo/controller/ManualModerationController.java) | 待审核内容、首次复核与申诉复核 |
| [作品与申诉](demo/demo/src/main/java/com/example/demo/controller/WorksController.java) | 作品操作、申诉提交与状态更新 |
| [前端依赖与命令](web/package.json) | Node.js 要求、开发、构建与测试命令 |
| [前端路由](web/src/router/index.js) | 用户页面与管理页面入口 |

现有基础测试可在后端目录执行 `.\mvnw.cmd test`，在前端目录执行 `npm run test:unit -- --run`。模型审核、视频处理与实时聊天的功能验证需要对应的 MongoDB、Redis 和模型服务。
