# Supply Chain Agent — LangChain v1 (EURI API) Assignment

Jupyter notebook implementation of all 7 steps of the assignment: a LangChain v1
`create_agent` agent pointed at the EURI API, with LangSmith tracing, four mock-data
tools, stateless vs. short-term vs. persistent memory, `@before_agent` guardrails,
and human-in-the-loop approval for state-changing actions.

## Files

| File | Purpose |
|---|---|
| `supply_chain_agent.ipynb` | The assignment notebook (run top to bottom) |
| `.env.example` | Template for secrets — copy to `.env` and fill in |
| `requirements.txt` | Python dependencies |
| `test_notebook_core.py` | Offline unit tests for the deterministic logic (no LLM, no network) |
| `agent_memory.db` | Created at runtime by Step 5 (SqliteSaver checkpointer) |
| `scripts/build_notebook.py` | Script that regenerates the notebook (source of truth for its cells) |

## Setup

```powershell
pip install -r requirements.txt
copy .env.example .env    # then edit .env and paste your real keys
```

`.env` contents (never commit this file):

```
EURI_API_KEY=your-euri-key
LANGSMITH_API_KEY=your-langsmith-key
```

> **Security note:** the version of `assignmentapex.txt` that circulated had the EURI key
> and LangSmith key hardcoded. Keys in `.env` are loaded at runtime by the notebook;
> treat the leaked keys as compromised and rotate them in the EURI and LangSmith dashboards.

## Running the notebook

Run the cells **in order** (Kernel → Restart & Run All works, except that Step 5 asks for
a manual kernel restart — the notebook tells you when).

Each agent call creates a trace in LangSmith under project **`apexagent-supply-chain`**,
where you can inspect tool calls, token counts and latency. If `LANGSMITH_API_KEY` is
missing from `.env`, tracing is switched off automatically instead of failing.

## What each step does

### Step 1 — Setup (EURI + LangSmith)
`ChatOpenAI(model="gpt-6.1-sol", base_url="https://api.euron.one/api/v1/euri", api_key=<from .env>)`.
LangSmith env vars are set (`LANGCHAIN_TRACING_V2`, `LANGSMITH_TRACING`, `LANGSMITH_API_KEY`,
`LANGSMITH_PROJECT="apexagent-supply-chain"`). A one-line smoke-test call verifies the endpoint.

### Step 2 — Tools over mock data
Four `@tool` functions over plain Python dicts, matching the client brief:
- `get_supplier(supplier_id)` — tier and country (Nanocore = SUP-001, tier 1, South Korea)
- `get_part_inventory(part)` — MCU X91: 142,000 units on hand, 18,500/day, 80,000 arriving within 9 days
- `days_of_cover(part)` — **computed by code**, never by the model: 142,000 / 18,500 ≈ **7.7 days**
  (≈ 12.0 days including incoming shipments)
- `list_affected_plants(part)` — Bangalore, Pune, Munich

### Step 3 — Statelessness first
An agent with **no checkpointer** is invoked twice. The follow-up *"which part did I
ask about?"* cannot be answered because the second invocation has no memory of the first.

### Step 4 — Short-term memory (`InMemorySaver`)
The same agent with a checkpointer. Two users = two `thread_id`s (`alice`, `bob`);
alice's MCU X91 conversation is answerable on follow-up, bob's thread never sees it.
`agent.get_state(config)` is inspected to show the stored messages and tool calls.

### Step 5 — Persistent memory (`SqliteSaver`)
Checkpointer switched to `SqliteSaver(sqlite3.connect("agent_memory.db"))`. A question is
asked on thread `alice-persist`, then the **kernel is restarted**; the next cell rebuilds
the agent from the `.db` file and the follow-up still names MCU X91 — state survived on disk.

### Step 6 — Guardrails (`@before_agent` middleware)
A `@before_agent` middleware (`can_jump_to=["end"]`) runs before every model call:
1. **Prompt-injection block** — messages containing *ignore all previous instructions*,
   *system prompt* (reveal …), *dump database*, or *show me API key* get a fixed refusal
   and jump straight to the end; the model is never invoked.
2. **PII rule** — supplier contact emails and phone numbers are regex-redacted from tool
   results, so they can never reach an answer.

The notebook shows two **blocked** requests and one **allowed** request.

### Step 7 — Human in the loop
`draft_purchase_order` is the only mutating tool. `HumanInTheLoopMiddleware` with
`interrupt_on={"draft_purchase_order": ...}` pauses the graph right after the model
proposes the call — before it runs. The notebook shows the interrupt payload, then
resumes the same thread with `Command(resume={"decisions": [{"type": "approve"}]})`
(order runs) and a second order that is **rejected** (nothing runs).

## Tests

`test_notebook_core.py` covers the deterministic parts without any API call:

```powershell
python -m pytest test_notebook_core.py -q
```

It checks the brief's numbers (142,000 / 18,500 / 80,000), the days-of-cover math,
tool error handling, all four injection patterns (case-insensitive), legitimate
requests passing the guard, and email/phone redaction.