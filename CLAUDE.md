# Agent Memory Deployment Guide

本仓库记录 Claude Code + Hindsight 记忆系统的完整部署、调试和运维经验。面向 AI agent（Claude Code）使用，提供从零部署到故障排除的全流程指引。

## 仓库结构

```
CLAUDE.md                          ← 你正在读的文件（agent 入口）
HINDSIGHT_WINDOWS_DEPLOY.md        ← Windows 客户端完整部署指南（含所有修复步骤）
DEBUG_REPORT.md                    ← 生产环境调试报告（含时间线和根因分析）
patches/                           ← 需要手动应用的补丁
  01-utf8-stdin-fix.patch.md       ← Windows GBK 编码修复
  02-mcp-max-tokens-fix.patch.md   ← MCP tool max_tokens 参数修复
```

## 快速导航

### 首次部署

按 `HINDSIGHT_WINDOWS_DEPLOY.md` 顺序执行。核心步骤：

1. 安装插件（marketplace 或手动 clone）
2. 安装 Python `mcp` 包
3. 替换 `python3` 为真实 Python 路径（`.mcp.json` + `hooks.json`）
4. 应用 UTF-8 stdin 补丁（4 个 hook 脚本）
5. 应用 max_tokens 补丁（`mcp_server.py`）
6. 配置 `~/.hindsight/claude-code.json`
7. 重启 Claude Code

### 遇到问题时

查阅 `DEBUG_REPORT.md`，其中包含完整的故障时间线和排查方法论。

### 需要修改插件代码时

参考 `patches/` 目录中的补丁说明，包含修改前后的代码对比。

## 插件关键文件位置

| 文件 | 路径 | 用途 |
|------|------|------|
| MCP 入口 | `<PLUGIN>/scripts/mcp_server.py` | MCP tool（recall/ingest/pages） |
| Auto-recall | `<PLUGIN>/scripts/recall.py` | UserPromptSubmit hook |
| Auto-retain | `<PLUGIN>/scripts/retain.py` | Stop hook |
| Session start | `<PLUGIN>/scripts/session_start.py` | SessionStart hook |
| Session end | `<PLUGIN>/scripts/session_end.py` | SessionEnd hook |
| HTTP client | `<PLUGIN>/scripts/lib/client.py` | 与 Hindsight API 通信 |
| Config loader | `<PLUGIN>/scripts/lib/config.py` | 加载配置（defaults → plugin → user → env） |
| Hook config | `<PLUGIN>/hooks/hooks.json` | Hook 注册 |
| MCP config | `<PLUGIN>/.mcp.json` | MCP server 注册 |

`<PLUGIN>` = `~/.claude/plugins/cache/hindsight/hindsight-memory/<version>/`

## 配置层级

配置按优先级从低到高：

1. 插件内置默认值（`DEFAULTS` dict in `lib/config.py`）
2. 插件 `settings.json`（`<PLUGIN>/settings.json`）
3. **用户配置**（`~/.hindsight/claude-code.json` — 推荐在此覆盖）
4. 环境变量（`HINDSIGHT_*`）

## 已知 Windows 专项问题

| 问题 | 影响 | 修复 |
|------|------|------|
| `python3` 是 Windows Store stub | 所有 hook 和 MCP 启动失败 | 替换为真实 Python 路径 |
| `sys.stdin` 默认 GBK 编码 | 中文 prompt 触发 recall 时乱码 | UTF-8 stdin 重包装 |
| `max_results` 被当作 `max_tokens` | MCP tool recall 始终返回空 | 固定 `max_tokens=1024` |
| `/reload-plugins` 不重启 MCP 进程 | 代码修改后不生效 | 完全退出并重启 Claude Code |
| `enableKnowledgeTools` 默认 false | MCP server 启动后立即退出 | 用户配置中设为 `true` |
