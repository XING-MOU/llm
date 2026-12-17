# AGENTS.md

`xing`（`com.xing:llm`）仓库的 AI 编码助手协作指南。

## 语言与沟通约定

- 始终使用中文回复用户。
- 保留仓库中已有的中文注释、文档与根目录设计说明（`MCP学习笔记.md`、`MCP网关设计.md`、`MCP-returnDirect说明.md`、`MCP-stdio鉴权与多用户说明.md`）。

## 项目概览

这是一个基于 Java 21 + Spring Boot（`3.5.6`）的多模块 Maven 示例工程，涵盖 Spring AI（`1.1.0`）、Spring AI Alibaba / DashScope（`1.1.0.0`）、LangChain4j（`1.8.0` / `1.8.0-beta15`）、Model Context Protocol（MCP）以及 RAG 文档读取能力。

## 构建与运行

在仓库根目录使用 Maven Wrapper 执行命令：

```powershell
# 构建全部模块（跳过测试）
.\mvnw.cmd clean install -DskipTests

# 运行指定 Spring Boot 模块
.\mvnw.cmd spring-boot:run -pl ai-framework/springai
```

在 bash / Unix 环境下，将 `.\mvnw.cmd` 替换为 `./mvnw`。

- 运行 `mcp/mcp-client` 前需要注意：其 `application.yml` 默认通过 stdio 启动 `mcp/mcp-server-stdio/target/mcp-server-stdio-0.0.1-SNAPSHOT.jar`，如果启用了 stdio 传输，请先打包 `mcp/mcp-server-stdio`（例如 `.\mvnw.cmd package -pl mcp/mcp-server-stdio -DskipTests`）。

## 模块结构

| 模块路径 | 根包名 | 端口 | 说明 |
| --- | --- | --- | --- |
| `ai-framework/springai` | `com.xing.llm` | `8080`（默认） | Spring AI Alibaba（DashScope）、Ollama、MySQL JDBC 对话记忆（见 `spring-ai-memory.sql`）、Prompt 模板与结构化输出 |
| `ai-framework/langchain4j` | `com.xing.llm` | `8022` | LangChain4j OpenAI 兼容模式接入 DashScope、AI Service、工具调用、Redis 对话记忆（`RedisChatMemoryStore`） |
| `ai-framework/function-call` | `com.xing.llm` | `8013` | Spring AI OpenAI 兼容模式下的 Function/Tool Calling 示例（订单查询、时间工具、拼多多退款流程） |
| `mcp/mcp-client` | `cn.hollis.llm.mentor` | `8001` | Spring AI MCP Client（`SYNC`），演示 `stdio`、`sse`、`streamable-http` 连接及 `returnDirect` 回调 |
| `mcp/mcp-server-sse` | `cn.hollis.llm.mentor` | `8003` | Spring AI MCP SSE 服务端（`/sse`、`/mcp/messages`） |
| `mcp/mcp-server-sse-https` | `cn.hollis.llm.mentor` | `8443` | HTTPS MCP SSE 服务端，包含 `AuthInterceptor` 与 `keystore.p12` |
| `mcp/mcp-server-stdio` | `cn.hollis.llm.mentor` | 无（`stdio`） | 非 Web MCP stdio 服务端（`web-application-type: none`、`banner-mode: off`、`logging.level.root: OFF`） |
| `mcp/mcp-server-streamable` | `cn.hollis.llm.mentor` | `8004` | Streamable HTTP MCP 服务端（`context-path: /stream/test`，端点 `/api/mcp`） |
| `rag` | `com.xing.llm` | `8080`（默认） | 基于策略模式的文档读取（`DocumentReaderStrategy`、`JsonReaderStrategy`、`TextReaderStrategy`）与 Spring AI PDF 读取器 |

## 配置与敏感信息

- `application-local.yml` 和 `application-prod.yml` 已在 `.gitignore` 中忽略。本地 API Key、数据库密码、Redis 凭据等请放在 `application-local.yml` 或环境变量中，不要直接把真实密钥写进 `application.yml` 占位符。
- 配置了 `spring.profiles.active: local` 的模块（`springai`、`langchain4j`、`mcp-client`、`rag`）启动时会自动加载 `application-local.yml`。

## 代码与仓库规范

- 按模块区域保持现有根包名不变：`ai-framework/*` 与 `rag` 使用 `com.xing.llm`，`mcp/*` 使用 `cn.hollis.llm.mentor`。
- 在 `mcp/mcp-server-stdio` 中不要开启 Spring Boot Banner 或控制台日志输出；标准输出（stdout）必须保留给 MCP JSON-RPC 通信帧。
- 除非明确要求，不要修改或暂存 `rag/RAG材料` 下的素材文件。
