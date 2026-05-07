# Patch 02: MCP Tool max_tokens Fix

## Problem

`mcp_server.py` line 136 passes `max_results` (semantic: max number of results) as `max_tokens` (semantic: max token budget for response) to the Hindsight recall API.

```python
# Before (broken)
def agent_knowledge_recall(query: str, max_results: int = 10) -> str:
    resp = _client.recall(bank_id=_default_bank_id, query=query, max_tokens=max_results, ...)
```

The server interprets `max_tokens=10` as a cap of 10 tokens total. Since each memory fact is typically 50-200 tokens, no results fit within the budget and recall always returns empty.

## Affected File

- `<PLUGIN>/scripts/mcp_server.py` (line ~136)

## Fix

```python
# After (fixed)
def agent_knowledge_recall(query: str, max_results: int = 10) -> str:
    resp = _client.recall(bank_id=_default_bank_id, query=query, max_tokens=1024, ...)
```

## Verification

```bash
# Should return results:
curl -s -X POST "http://<server>/v1/default/banks/claude_code/memories/recall" \
  -H "Content-Type: application/json" \
  -d '{"query": "test", "max_tokens": 1024, "budget": "mid"}'

# Should return empty (the bug):
curl -s -X POST "http://<server>/v1/default/banks/claude_code/memories/recall" \
  -H "Content-Type: application/json" \
  -d '{"query": "test", "max_tokens": 10, "budget": "mid"}'
```

## Important Note

After applying this fix, you MUST fully restart Claude Code (not just `/reload-plugins`). The `/reload-plugins` command may not restart the MCP subprocess, causing the old code to remain active.

## Symptoms If Missing

- `agent_knowledge_recall()` always returns `{"results": [], ...}`
- Hook auto-recall works fine (uses different code path with `max_tokens=1024`)
- Direct API calls with `max_tokens >= 512` return results normally
