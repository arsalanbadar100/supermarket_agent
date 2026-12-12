# Campus Mart Assistant (HCCDA-AI Final Lab 2)

**Name:** Arsalan Badar
**Roll number:** 
**Class:** HCCDA-AI-Batch-2-Morning

A small AI agent for a supermarket:

- `search_policy`: RAG tool over `data/store_policy.txt`
- `check_stock`: MCP tool served by `stock_server.py`
- The agent uses one tool, both tools, or says it does not know.

## Run

Install [uv](https://docs.astral.sh/uv/), then run these from this folder:

```
uv sync
ollama pull nomic-embed-text
ollama pull qwen3.5:4b
uv run agent.py
```

## Screenshots

Output of the five test questions is in `screenshots/`.
