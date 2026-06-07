# 03 · LangGraph

LangGraph gives you **explicit control over the agent loop** as a graph of nodes + edges over
shared state. `agent.py` shows the same ReAct loop three ways:

- **A** — hand-built `StateGraph` (you own `call_model`, `ToolNode`, the conditional edge)
- **B** — `create_agent` (the prebuilt version in 3 lines)
- **C** — memory via `InMemorySaver` (same `thread_id` → it remembers across turns)

## Run
```bash
pip install -r requirements.txt
python agent.py                          # needs OPENAI_API_KEY
```

## Notice
- Short-term memory = a **checkpointer** (thread-scoped); long-term = a **store** (cross-thread).
- `create_agent` (`from langchain.agents import create_agent`) is the current prebuilt ReAct agent;
  use `system_prompt=`. Its predecessor `create_react_agent` was deprecated in LangGraph 1.x
  (`prompt` → `system_prompt`); the script uses `create_agent`.

**Verified:** ✅ all three demos run; the memory demo recalls "Bengaluru" across turns.
