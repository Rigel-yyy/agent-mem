# Hindsight Memory Plugin — Windows 客户端部署指南

> 基于 hindsight-memory v0.6.0 + Claude Code，经过实际调试验证。
> 适用于 Windows 10/11 中文系统。

---

## 一、环境要求

| 组件 | 要求 | 验证命令 |
|------|------|----------|
| Claude Code | 最新版 | `claude --version` |
| Python 3.10+ | 需在 PATH 中可用 | `python --version` |
| pip | 随 Python 自带 | `pip --version` |

**注意**：Windows Store 版 `python3` 是 stub 程序（exit code 49），不可用。必须使用真实安装（如 miniconda3、官方安装包）。

### 1.1 Python 路径确认

```powershell
# 查找真实 Python 路径
where python

# 预期输出类似（选第一个真实路径）:
# E:\program\miniconda3\miniconda3\python.exe
```

记下这个路径，后续多处用到。下文用 `<PYTHON>` 指代，例如 `E:/program/miniconda3/miniconda3/python`。

---

## 二、安装步骤

### 2.1 添加 Hindsight 插件市场

```powershell
# 进入 Claude Code，执行 /plugin
# 在 marketplace source 输入框中填入:
https://github.com/vectorize-io/hindsight.git

# 如果超时，先设置环境变量:
$env:CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS = "300000"
```

> 如果 HTTPS 也超时，可手动 clone 到 `~/.claude/plugins/marketplaces/hindsight/`。

### 2.2 安装插件

```powershell
# 在 Claude Code 中执行:
/plugin
# 选择 "Install from marketplace" → 选择 "hindsight-memory"
```

安装完成后 `/reload-plugins` 使其生效。

### 2.3 安装 Python 依赖

插件唯一的外部依赖是 `mcp` 包：

```powershell
# 使用你的真实 Python 安装
<python路径> -m pip install mcp
```

### 2.4 修复 python3 → python 路径

插件的 `.mcp.json` 和 `hooks.json` 默认使用 `python3` 命令，Windows 上不可用。需要替换为真实 Python 路径。

**插件缓存路径**（下文用 `<PLUGIN>` 指代）：
```
C:\Users\<用户名>\.claude\plugins\cache\hindsight\hindsight-memory\0.6.0
```

需要修改两个文件：

**文件 1：`<PLUGIN>/.mcp.json`**
```json
{
  "mcpServers": {
    "hindsight": {
      "command": "<PYTHON路径>",
      "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/mcp_server.py"]
    }
  }
}
```
例：`"command": "E:/program/miniconda3/miniconda3/python"`

**文件 2：`<PLUGIN>/hooks/hooks.json`**

将 4 个 hook 中的 `python3` 替换为 `<PYTHON路径>`，并去掉 `|| python` fallback：

```json
{
  "hooks": {
    "SessionStart": [{
      "hooks": [{
        "type": "command",
        "command": "<PYTHON路径> \"${CLAUDE_PLUGIN_ROOT}/scripts/session_start.py\"",
        "timeout": 5
      }]
    }],
    "UserPromptSubmit": [{
      "hooks": [{
        "type": "command",
        "command": "<PYTHON路径> \"${CLAUDE_PLUGIN_ROOT}/scripts/recall.py\"",
        "timeout": 12
      }]
    }],
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": "<PYTHON路径> \"${CLAUDE_PLUGIN_ROOT}/scripts/retain.py\"",
        "timeout": 15,
        "async": true
      }]
    }],
    "SessionEnd": [{
      "hooks": [{
        "type": "command",
        "command": "<PYTHON路径> \"${CLAUDE_PLUGIN_ROOT}/scripts/session_end.py\"",
        "timeout": 10
      }]
    }]
  }
}
```

### 2.5 修复 Windows 中文编码问题

Windows 中文系统上 `sys.stdin` 默认使用 GBK (cp936) 编码，而 Claude Code 传入 UTF-8 JSON，导致中文乱码。

在以下 4 个文件顶部（`import json` 之前）添加 UTF-8 重包装代码：

- `<PLUGIN>/scripts/recall.py`
- `<PLUGIN>/scripts/retain.py`
- `<PLUGIN>/scripts/session_start.py`
- `<PLUGIN>/scripts/session_end.py`

在每个文件中找到：
```python
import json
import os
import sys
```

替换为：
```python
import io
import json
import os
import sys

# Fix encoding on Windows: sys.stdin defaults to the system locale (e.g. GBK/cp936)
# but Claude Code always sends UTF-8 JSON. Re-wrap stdin to decode as UTF-8.
if sys.stdin.encoding and sys.stdin.encoding.lower() not in ("utf-8", "utf8"):
    sys.stdin = io.TextIOWrapper(sys.stdin.buffer, encoding="utf-8")
```

### 2.6 修复 MCP tool recall 参数 Bug

`<PLUGIN>/scripts/mcp_server.py` 中 `max_results` 被错误当作 `max_tokens` 传入。

找到（约第 136 行）：
```python
resp = _client.recall(bank_id=_default_bank_id, query=query, max_tokens=max_results, budget="mid", timeout=10)
```

替换为：
```python
resp = _client.recall(bank_id=_default_bank_id, query=query, max_tokens=1024, budget="mid", timeout=10)
```

---

## 三、配置 Hindsight 连接

### 3.1 外部 API 模式（推荐）

创建用户配置文件 `~/.hindsight/claude-code.json`：

```json
{
  "hindsightApiUrl": "https://your-hindsight-server.com",
  "hindsightApiToken": "your-token-if-needed",
  "enableKnowledgeTools": true,
  "autoRecall": true,
  "autoRetain": true
}
```

**重要**：默认 `settings.json` 中 `enableKnowledgeTools` 为 `false`，必须在用户配置中设为 `true` 才能启用 MCP 知识工具。

### 3.2 本地守护进程模式

如果不使用外部 API，插件会自动启动 `hindsight-embed` 守护进程。需要：

```powershell
# 设置 LLM provider（三选一）
$env:OPENAI_API_KEY = "sk-your-key"
# 或
$env:ANTHROPIC_API_KEY = "your-key"
# 或
$env:HINDSIGHT_LLM_PROVIDER = "claude-code"

# 确保 uvx 可用（hindsight-embed 通过 uvx 安装）
pip install uvx
```

---

## 四、验证安装

### 4.1 检查 MCP 连接

```powershell
# 在 Claude Code 中执行:
/mcp

# 预期输出:
# plugin:hindsight-memory:hindsight: <python路径> ... - ✓ Connected
```

如果显示 `✗ Failed to connect`：
1. 确认 Python 路径正确
2. 确认 `mcp` 包已安装：`<PYTHON> -c "from mcp.server.fastmcp import FastMCP; print('OK')"`
3. 确认 `~/.hindsight/claude-code.json` 存在且 `enableKnowledgeTools: true`

### 4.2 测试记忆写入

在 Claude Code 中：
```
请用 agent_knowledge_ingest 工具写入一条测试记忆
```

### 4.3 测试记忆召回

在 Claude Code 中：
```
请用 agent_knowledge_recall 工具搜索刚才写入的内容
```

### 4.4 验证 Hook 工作正常

Hook 的 auto-recall 会在每条消息的 system-reminder 中注入 `<hindsight_memories>`。发送一条消息后检查是否出现该标签。

---

## 五、已知的 Windows 专项问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| `python3` 命令返回 exit code 49 | Windows Store stub | 替换为真实 Python 路径 |
| 中文 prompt 触发 recall 失败 | `sys.stdin` GBK 编码 | 添加 UTF-8 stdin 重包装 |
| MCP tool recall 返回空 | `max_results` 被当作 `max_tokens` | 固定 `max_tokens=1024` |
| 插件代码修改后不生效 | `/reload-plugins` 可能不重启 MCP 进程 | 完全退出并重启 Claude Code |

---

## 六、文件清单

安装和配置完成后，涉及的文件：

```
~/.claude/plugins/marketplaces/hindsight/          # 插件市场源码
~/.claude/plugins/cache/hindsight/hindsight-memory/0.6.0/  # 插件缓存（修改点）
  ├── .mcp.json                    # [已修改] python3 → python 路径
  ├── hooks/hooks.json             # [已修改] 4个hook的python3 → python 路径
  └── scripts/
      ├── mcp_server.py            # [已修改] max_tokens 修复
      ├── recall.py                # [已修改] UTF-8 stdin 重包装
      ├── retain.py                # [已修改] UTF-8 stdin 重包装
      ├── session_start.py         # [已修改] UTF-8 stdin 重包装
      └── session_end.py           # [已修改] UTF-8 stdin 重包装
~/.hindsight/claude-code.json                      # [新建] 用户配置
```
