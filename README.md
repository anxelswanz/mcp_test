# Claude Code MCP 完整教程

> 基于 `claude-code-best` 源码分析，系统学习 MCP（Model Context Protocol）

## 什么是这套教程

本教程从零开始教你理解并使用 Claude Code 的 MCP 功能。MCP 是让 Claude 能够"调用外部工具"的核心机制——它能让 Claude 连接数据库、控制浏览器、查询 API、操作文件系统等。

## 目录

| 文件 | 内容 | 难度 |
|------|------|------|
| [01-MCP是什么.md](./01-MCP是什么.md) | MCP 的概念、架构和工作原理 | 入门 |
| [02-快速开始.md](./02-快速开始.md) | 5 分钟上手第一个 MCP 服务器 | 入门 |
| [03-配置详解.md](./03-配置详解.md) | 所有配置方式、作用域、优先级 | 进阶 |
| [04-传输类型.md](./04-传输类型.md) | stdio / SSE / HTTP / WebSocket 详解 | 进阶 |
| [05-工具发现与调用.md](./05-工具发现与调用.md) | MCP 工具如何被发现和调用 | 进阶 |
| [06-实战案例.md](./06-实战案例.md) | 真实可用的 MCP 配置案例集 | 实战 |
| [07-进阶功能.md](./07-进阶功能.md) | 权限管理、企业策略、内置 MCP | 高级 |

## 快速参考

```bash
# 添加 MCP 服务器（用户级）
claude mcp add <name> -s user -- <command> [args...]

# 列出所有 MCP 服务器
claude mcp list

# 移除 MCP 服务器
claude mcp remove <name> -s user

# 添加远程 HTTP 类型
claude mcp add <name> -s user -t http -u https://your-server.com/mcp
```

工具调用格式：`mcp__<服务器名>__<工具名>`

---

*源码参考：`/Users/ronghuizhong/Documents/LLM/claude-code-best/claude-code-main`*
