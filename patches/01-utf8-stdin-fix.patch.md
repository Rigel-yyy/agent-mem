# Patch 01: UTF-8 Stdin Fix for Windows

## Problem

Windows 中文系统上 `sys.stdin` 默认使用 GBK (cp936) 编码。Claude Code 通过 hook 传入的 JSON 始终是 UTF-8。`json.load(sys.stdin)` 用 GBK 解码 UTF-8 字节流，导致中文变为乱码。

后续 HTTP 请求虽然正确使用 UTF-8 编码，但 query 内容已经是乱码，服务端 embedding tokenizer 无法处理。

## Verification

```python
import sys, locale
print(sys.stdin.encoding)          # gbk (cp936) on Chinese Windows
print(locale.getpreferredencoding())  # cp936
```

## Affected Files

All four hook scripts that read JSON from stdin:

- `<PLUGIN>/scripts/recall.py`
- `<PLUGIN>/scripts/retain.py`
- `<PLUGIN>/scripts/session_start.py`
- `<PLUGIN>/scripts/session_end.py`

## Fix

In each file, find the import block:

```python
import json
import os
import sys
```

Replace with:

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

## Notes

- This patch is a no-op on Linux/macOS where `sys.stdin.encoding` is already UTF-8.
- `sys.stdin.buffer` provides access to the raw byte stream; `TextIOWrapper` only changes the decoding.
- The `mcp_server.py` is NOT affected because MCP protocol passes arguments via function parameters, not stdin.

## Symptoms If Missing

- All recall queries with Chinese text return empty results
- Server logs show `TypeError: TextEncodeInput must be Union[TextInputSequence, Tuple[InputSequence, InputSequence]]`
- Server logs show garbled Chinese in query field (e.g. `浣犲彲浠ョ洿鎺ヨ浆鎹㈠苟闃呰`)
