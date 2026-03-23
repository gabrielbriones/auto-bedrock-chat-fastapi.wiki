# auto-bedrock-chat-fastapi Wiki

Welcome to the **auto-bedrock-chat-fastapi** documentation wiki. This library lets you add AI chat capabilities powered by Amazon Bedrock to any FastAPI application — or any framework via an OpenAPI spec — with minimal setup.

---

## 📚 Wiki Pages

| Page | Description |
|------|-------------|
| [Architecture](architecture.md) | System components, data flow, and module overview |
| [Configuration](configuration.md) | All settings, `.env` reference, code overrides |
| [FastAPI Plugin Integration](fastapi-plugin.md) | How to add the plugin to a FastAPI app, with examples |
| [OpenAPI Integration](openapi-integration.md) | Framework-agnostic usage via OpenAPI specs (Express.js, Flask, etc.) |
| [Tool Calling](tool-calling.md) | How tools are generated from OpenAPI specs and called by the AI |
| [Chat UI](chat-ui.md) | Built-in web chat interface, endpoints, and UI customization |
| [WebSocket Client](websocket-client.md) | Python WebSocket client script, connection options, auth examples |
| [Authentication](authentication.md) | All auth methods, credential flow, and verification endpoint |
| [RAG Feature](rag-feature.md) | Web crawler, vector DB, embedding pipeline, hybrid search |
| [Token Management](token-management.md) | Input token limits, AI summarization, text truncation |
| [CI Pipelines](ci-pipelines.md) | GitHub Actions for tests, linting, and code quality |
| [CD Pipelines](cd-pipelines.md) | GitHub Actions for builds, Docker, staging, and production |

---

## 🚀 Quick Navigation

**New to the project?** Start with [Architecture](architecture.md), then [FastAPI Plugin Integration](fastapi-plugin.md).

**Configuring the plugin?** See [Configuration](configuration.md).

**Adding authentication?** See [Authentication](authentication.md).

**Working with AI knowledge bases?** See [RAG Feature](rag-feature.md).

**Running in CI/CD?** See [CI Pipelines](ci-pipelines.md) and [CD Pipelines](cd-pipelines.md).
