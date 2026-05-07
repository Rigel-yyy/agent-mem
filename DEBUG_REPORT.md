# Hindsight 记忆服务调试报告

> 生成时间: 2026-05-06
> 服务地址: http://127.0.0.1:50002
> Bank: claude_code

---

## 一、服务状态

| 检查项 | 结果 |
|--------|------|
| API 健康检查 | `{"status":"healthy","database":"connected"}` |
| Bank 列表 | 1 个 bank: `claude_code` (2026-05-06 09:52 创建) |
| Document 列表 | 1 个 document: `test-connection` (55 字符, 0 条 memory unit) |
| LLM 连通性 | 正常 (API key 有效, 能收到 400 参数错误响应) |
| Embedding 模型 | `bge-small-en-v1.5` 已加载, 能正常编码 UTF-8 中文 |
| 服务进程 | `hindsight-api` PID 853271, 自 2026-04-28 运行至今 |
| PostgreSQL | pg0 内置实例运行正常, 端口 5432 |
| 内存占用 | ~934MB RSS |

---

## 二、发现的两个 Bug

### Bug 1: Recall query 中文乱码 → Embedding 失败

**现象**: 所有来自客户端插件的 recall 请求，中文部分呈现为乱码，导致 embedding 抛出 TypeError。

**错误信息**:
```
TypeError: TextEncodeInput must be Union[TextInputSequence, Tuple[InputSequence, InputSequence]]
```

**调用链**:
```
recall.py (客户端 hook)
  → POST /v1/default/banks/claude_code/memories/recall {"query": "<乱码文本>"}
    → memory_engine._search_with_retries()
      → embedding_utils.generate_embeddings_batch(embeddings, [query])
        → embeddings.py:207  self._model.encode(texts)
          → tokenizer 抛出 TextEncodeInput 错误
```

**关键证据 -- 日志中的 query 对比**:

| 时间 | query 内容 | 结果 |
|------|-----------|------|
| 08:08 | `浣犲彲浠ョ洿鎺ヨ浆鎹㈠苟闃呰…` | **失败** (TextEncodeInput) |
| 08:19 | `鐜板湪璁╂垜浠�鍏虫敞 additional corrections…` | **失败** (TextEncodeInput) |
| 08:26 | `鎴戝綋鐒跺笇鏈涗娇鐢ㄦ彃浠剁殑瀹屾暣鍔熻兘…` | **失败** (TextEncodeInput) |
| 17:52 | `测试消息` | **成功** |
| 17:53 | `测试消息 验证连接` | **成功** |
| 18:26 | `测试消息 验证 Hindsight 连接 hello world` | **成功** |
| 18:53 | `test query hello world` (curl 直接测试) | **成功** |
| 18:53 | `测试中文查询` (curl 直接测试) | **成功** |

**分析**:

1. 服务端 embedding 对正常 UTF-8 中文和英文都能正确处理，问题不在服务端
2. 成功的请求来自 curl 直接测试和某次手动测试，失败的请求全部来自 Claude Code 插件
3. 乱码文本特征: 看起来像 UTF-8 字节流被错误编码后产生的内容，不是简单的 GBK↔UTF-8 双重编码（已验证 gb18030/latin-1/cp1252 均无法还原）
4. **最可能的根因**: 客户端 `recall.py` 读取 Claude Code 的 JSONL transcript 或 stdin JSON 时，编码处理有误

**客户端需要排查的位置**:

- `hindsight-integrations/claude-code/scripts/recall.py` -- 读取 stdin JSON 中 `prompt` 字段的编码方式
- `hindsight-integrations/claude-code/scripts/lib/content.py` -- 解析 transcript JSONL 文件的编码方式
- Claude Code 传递给 hook 的 JSON 数据本身的编码（是 UTF-8 字节流还是其他？）
- Python 进程的默认编码 (`sys.stdin.encoding`, `locale.getpreferredencoding()`)

**验证方法**:

在客户端开发机上，开启 debug 模式后发送一条中文 prompt，对比以下内容：

```bash
# 1. 插件收到的原始 query (recall.py 的 debug 日志)
# 2. 实际发送给 Hindsight API 的 HTTP body
# 3. Hindsight 日志中记录的 query
```

三者的中文是否一致，定位编码断裂发生在哪一步。

---

### Bug 2: Retain fact extraction 失败 (max_tokens 超限)

**现象**: Retain 写入 document 后，LLM fact extraction 全部失败，产生 0 条 memory unit。

**错误信息**:
```
HTTP 400: {"code": 400, "message": "<400> InvalidParameter: Range of max_tokens should be [1, 32768]"}
```

**调用链**:
```
POST /v1/default/banks/claude_code/memories (retain)
  → retain orchestrator
    → fact_extraction._extract_facts_from_chunk()
      → LLM call with max_tokens=64000
        → GPU Geek API 返回 400 (qwen-turbo-latest 上限 32768)
      → 重试 3 次 × 4 attempts = 12 次 API 调用均失败
    → 0 facts extracted
```

**分析**:

- Hindsight 默认 `HINDSIGHT_API_RETAIN_MAX_COMPLETION_TOKENS=64000`
- `Vendor3/qwen-turbo-latest` 的 max_tokens 上限为 32768
- LLM API key 有效，认证没问题，是参数范围问题

**修复方法**:

在 `/usr/local/bin/hindsight-start.sh` 中添加:

```bash
export HINDSIGHT_API_RETAIN_MAX_COMPLETION_TOKENS=32768
```

然后重启服务:

```bash
pkill -f hindsight-api
sleep 3
su - hindsight -s /bin/bash -c 'nohup /usr/local/bin/hindsight-start.sh > /home/hindsight/hindsight.log 2>&1 &'
```

---

## 三、端到端验证步骤

修复 Bug 2 后，用以下步骤验证完整流程：

### 3.1 验证 Retain (存储)

```bash
curl --noproxy '*' -s -X POST "http://127.0.0.1:50002/v1/default/banks/claude_code/memories" \
  -H 'Content-Type: application/json' \
  -d '{
    "content": [{"text": "用户偏好: 使用 Python 3.12, 偏好 type hints, 不喜欢动态类型。项目使用 uv 作为包管理器。", "document_id": "test-retain-001"}],
    "async": false
  }'
```

预期: 返回 operation 结果，memory_unit_count > 0

### 3.2 验证 Recall (检索)

```bash
# 英文查询
curl --noproxy '*' -s -X POST "http://127.0.0.1:50002/v1/default/banks/claude_code/memories/recall" \
  -H 'Content-Type: application/json' \
  -d '{"query": "What programming language does the user prefer?"}'

# 中文查询
curl --noproxy '*' -s -X POST "http://127.0.0.1:50002/v1/default/banks/claude_code/memories/recall" \
  -H 'Content-Type: application/json' \
  -d '{"query": "用户用什么编程语言？"}'
```

预期: 两个查询都返回之前 retain 的记忆

### 3.3 检查 Document 列表

```bash
curl --noproxy '*' -s "http://127.0.0.1:50002/v1/default/banks/claude_code/documents" | python3 -m json.tool
```

预期: 看到 `test-retain-001`，且 `memory_unit_count > 0`

### 3.4 客户端插件验证

修复编码问题后，在 Claude Code 中：

1. 发送一条中文 prompt: `请记住：我的项目使用 Python 3.12`
2. 等待回复结束 (Stop hook 触发 retain)
3. 开新会话，发送: `我的项目用什么语言？`
4. 检查 Claude 是否能回忆起之前的中文内容

同时观察服务端日志:

```bash
tail -f /home/hindsight/hindsight.log | grep -v "WORKER_STATS"
```

---

---

## 四、客户端排查与修复

### 排查思路

采用分层追踪法，沿数据流逐层定位编码断裂点：

```
Claude Code (UTF-8 JSON) → stdin → recall.py (json.load) → client.py (HTTP POST) → Hindsight API
                                  ↑ 断裂点
```

**第一层：确认服务端无问题**

报告中已验证：curl 直接发送中文/英文 recall 请求均成功。服务端 embedding 对 UTF-8 中文处理正常。排除服务端。

**第二层：对比成功和失败的请求差异**

| 来源 | query 编码 | 结果 |
|------|-----------|------|
| curl 直接发送 | UTF-8 | 成功 |
| 插件 MCP 工具 (agent_knowledge_recall) | UTF-8 | 成功 |
| 插件 hook (recall.py) | 乱码 | 失败 |

关键发现：**只有经过 hook 脚本 `sys.stdin` 的中文才乱码**。

**第三层：定位 hook 脚本中的编码问题**

检查 `recall.py` 的 stdin 读取方式：

```python
# recall.py:87 — 直接使用 sys.stdin
hook_input = json.load(sys.stdin)
```

检查客户端 Python 环境的默认编码：

```
sys.stdin.encoding:          gbk (cp936)
sys.stdout.encoding:         gbk (cp936)
locale.getpreferredencoding(): cp936
sys.getdefaultencoding():    utf-8
```

**根因确认**：Windows 中文系统上 `sys.stdin` 默认使用 GBK (cp936) 编码，而 Claude Code 传入的 JSON 始终是 UTF-8。`json.load(sys.stdin)` 用 GBK 解码 UTF-8 字节流，导致中文变为乱码。后续 `client.py` 的 `json.dumps(body).encode()` 虽然正确使用 UTF-8 编码 HTTP body，但此时 query 已经是乱码了。

**第四层：确认影响范围**

所有使用 `json.load(sys.stdin)` 的 hook 脚本都受影响：

| 脚本 | Hook 事件 | 影响 |
|------|----------|------|
| `session_start.py` | SessionStart | 较小（不传中文 query） |
| `recall.py` | UserPromptSubmit | **严重**（中文 prompt 全部乱码） |
| `retain.py` | Stop | 较小（读取文件而非 stdin 中文） |
| `session_end.py` | SessionEnd | 较小（同 session_start） |

### 修复方案

在每个 hook 脚本顶部，将 `sys.stdin` 重包装为 UTF-8 编码：

```python
import io
import sys

if sys.stdin.encoding and sys.stdin.encoding.lower() not in ("utf-8", "utf8"):
    sys.stdin = io.TextIOWrapper(sys.stdin.buffer, encoding="utf-8")
```

此修复：
- 仅在非 UTF-8 编码环境（Windows GBK）下生效
- 不影响 Linux/macOS 等默认 UTF-8 的系统
- 使用 `sys.stdin.buffer` 保留原始字节流，只改变解码方式

### 验证结果

模拟 hook 传入中文 JSON，验证 UTF-8 roundtrip：

```
输入: {"prompt": "测试中文查询 hello world"}
结果: Length match: True, Content match: True, UTF-8 roundtrip OK: True
```

---

## 五、修复清单

| 项目 | 问题 | 修复 | 状态 |
|------|------|------|------|
| 客户端: recall.py | stdin GBK 解码 UTF-8 → 乱码 | 添加 UTF-8 stdin 重包装 | ✅ 已修复 |
| 客户端: retain.py | stdin GBK 解码 UTF-8 | 添加 UTF-8 stdin 重包装 | ✅ 已修复 |
| 客户端: session_start.py | stdin GBK 解码 UTF-8 | 添加 UTF-8 stdin 重包装 | ✅ 已修复 |
| 客户端: session_end.py | stdin GBK 解码 UTF-8 | 添加 UTF-8 stdin 重包装 | ✅ 已修复 |
| 服务端: max_tokens | 64000 > qwen-turbo-latest 上限 32768 | 设置 `HINDSIGHT_API_RETAIN_MAX_COMPLETION_TOKENS=32768` | ✅ 已修复 |
| 客户端: mcp_server.py | `max_results` 被当作 `max_tokens` 传入 (10 vs 1024) | 改为固定 `max_tokens=1024` | ✅ 已修复 |

---

## 五-B、Bug 3 排查记录 (MCP tool recall 返回空)

### 现象

Hook auto-recall（`recall.py`）工作正常，但 MCP tool `agent_knowledge_recall` 始终返回空结果。服务端确认 embedding 向量完整（384 维），直接 curl 测试 recall 能返回数据。

### 排查过程

**对比两条 recall 路径的数据流：**

| 路径 | 代码位置 | `max_tokens` 值 | 结果 |
|------|----------|----------------|------|
| Hook | `recall.py` → `client.recall(max_tokens=1024)` | 1024 | ✅ 正常 |
| MCP tool | `mcp_server.py` → `_client.recall(max_tokens=max_results)` | **10** | ❌ 返回空 |

**根因**：`mcp_server.py:136` 中 `max_results`（结果数量，默认 10）被错误当作 `max_tokens`（token 预算）传入服务端 API。服务端按 `max_tokens=10` 限制返回内容的总 token 数，导致任何单条记忆（通常 >50 tokens）都无法返回。

**验证**：用 curl 直接向服务端发送 `max_tokens=10` 的请求返回空，改为 `max_tokens=1024` 后返回 14 条结果。

### 修复

```python
# mcp_server.py — 修复前
resp = _client.recall(bank_id=_default_bank_id, query=query, max_tokens=max_results, budget="mid", timeout=10)

# mcp_server.py — 修复后
resp = _client.recall(bank_id=_default_bank_id, query=query, max_tokens=1024, budget="mid", timeout=10)
```

### 验证结果

重启 Claude Code session 后，`agent_knowledge_recall(query="修复了什么问题", max_results=3)` 成功返回 13 条中文记忆结果，包含完整的 facts、entities 和 metadata。

---

## 六、最终验证结果 (2026-05-06 23:59)

全部三个 Bug 修复后，端到端验证通过：

| 功能 | 验证方式 | 结果 |
|------|----------|------|
| Auto-recall (hook) | 发送中文 prompt，观察 system-reminder | ✅ 每次都注入相关记忆 |
| Auto-retain (hook) | 对话结束后检查 bank | ✅ 自动提取 facts 和 observations |
| MCP tool recall | `agent_knowledge_recall(query="修复了什么问题")` | ✅ 返回 13 条中文结果 |
| MCP tool ingest | `agent_knowledge_ingest(title="hello-world-memory", ...)` | ✅ 成功写入并提取记忆 |
| Fact extraction | 服务端检查 memory_unit_count | ✅ >0，含 world/experience/observation |
| Embedding | 服务端 SQL 查询 vector_dims | ✅ 全部 384 维，无 NULL |
| Entity recognition | recall 返回 entities 字段 | ✅ 正确识别 (Claude Code, GBK, UTF-8 等) |

---

## 七、服务端日志关键时间线

| 时间 (UTC+8) | 事件 | 结果 |
|--------------|------|------|
| 04-28 17:52 | 服务启动 | 成功 |
| 05-06 07:54 | 首次 recall (Plugin query) | **失败** (乱码 + embedding 错误) |
| 05-06 08:08~09:00 | ~10 次 recall (来自插件) | **全部失败** (乱码 + embedding 错误) |
| 05-06 11:20 | recall (来自插件) | **失败** (乱码 + embedding 错误) |
| 05-06 17:52 | recall `测试消息` | **成功** (0 facts, 因为无数据) |
| 05-06 17:53 | batch retain `test-connection` | **失败** (max_tokens 64000 > 32768) |
| 05-06 18:21~18:26 | recall (来自插件) | **失败** (乱码 + embedding 错误) |
| 05-06 18:26 | recall `测试消息 验证 Hindsight 连接 hello world` | **成功** |
| 05-06 18:28 | batch retain `test-connection` (重试) | **失败** (max_tokens 64000 > 32768) |
| 05-06 18:53 | recall 英文/中文 (curl 直接测试) | **成功** |

---

## 五、客户端插件排查清单

- [ ] 检查 `recall.py` 读取 stdin 的方式 (`sys.stdin.buffer.read()` vs `sys.stdin.read()`)
- [ ] 检查 `json.loads()` 解析含中文的 JSON 是否正常
- [ ] 检查 `content.py` 读取 JSONL transcript 文件的编码 (`open(path, 'r', encoding='utf-8')`)
- [ ] 检查客户端 Python 进程的 locale (`python3 -c "import sys; print(sys.stdin.encoding)"`)
- [ ] 检查 HTTP 请求的 Content-Type 和 body 编码 (urllib 是否自动处理 UTF-8)
- [ ] 开启 `debug: true` 后发送中文 prompt，对比日志中每一步的文本内容
- [ ] 对比成功请求 (curl) 和失败请求 (插件) 的 HTTP body 差异
