# LexOne MCP Server — Documentation

## What Is MCP Here

MCP (Model Context Protocol, by Anthropic) is a standard way to expose tools to an LLM agent. Instead of hard-coding tool logic inside the agent, the agent calls the MCP server over HTTP and the MCP server executes the tool (DB query, API call, calculation) and returns structured results.

Think of it as: **the agent's hands** — the agent reasons, the MCP server acts.

---

## What You've Already Started

- **Runtime:** Python on AWS Lambda
- **Transport:** HTTP via API Gateway (Lambda URL or API GW endpoint)
- **Vector DB:** Cloud-hosted DB that supports vector search (Supabase pgvector based on the `supabase/` directory in this repo)

This is a solid foundation. Lambda is stateless and scales automatically, which is exactly right for MCP tools (each tool invocation is an independent call).

---

## MCP Transport: HTTP/SSE on Lambda

MCP supports two transports:
- `stdio` — for local processes (irrelevant here)
- **HTTP + SSE** — for remote servers, works perfectly with Lambda + API Gateway

Your Lambda handler receives an MCP-formatted JSON request, runs the tool, and returns an MCP-formatted JSON response. The ADK agent calls this via `MCPToolset` with the Lambda URL.

```python
# agent.py — connecting ADK to your MCP server
from google.adk.tools.mcp_tool.mcp_toolset import MCPToolset, SseServerParams

mcp_tools = MCPToolset(
    connection_params=SseServerParams(
        url=os.environ["MCP_SERVER_URL"],  # your Lambda URL / API GW endpoint
        headers={"x-api-key": os.environ["MCP_API_KEY"]},
    )
)

agent = Agent(
    name="lexone_assistant",
    model="gemini-2.0-flash",
    tools=[mcp_tools],  # agent discovers all tools from MCP server automatically
    ...
)
```

---

## Tools to Build in the MCP Server

These are the specific functions the agent will be able to call. Each one is a Python function in Lambda.

### 1. `search_lawyers`
**Purpose:** Vector search — find lawyers by specialty, location, or natural language description.

```python
def search_lawyers(query: str, location: str = None, limit: int = 5) -> list[dict]:
    """
    Embed `query` with a text embedding model, search the vector DB for
    similar lawyer profiles, return top matches.
    
    Returns: [{user_id, name, about, rating, location, plan, similarity_score}]
    """
```

**Vector DB:** Embed lawyer `about` + `specialty` fields on profile create/update, store in Supabase `pgvector`. On search: embed the query, do `<->` cosine similarity search.

---

### 2. `get_lawyer_profile`
**Purpose:** Fetch a specific lawyer's full profile by user_id.

```python
def get_lawyer_profile(user_id: str) -> dict:
    """Returns full lawyer profile including credentials, reviews, availability."""
```

---

### 3. `get_open_cases` *(lawyer-facing, authenticated)*
**Purpose:** Let the agent pull a lawyer's open cases for the case Q&A feature.

```python
def get_open_cases(tasker_id: str) -> list[dict]:
    """Returns open cases for a lawyer: reference_id, client_name, description, status."""
```

---

### 4. `get_case_activities` *(lawyer-facing, authenticated)*
**Purpose:** Pull activities/todos for a specific case.

```python
def get_case_activities(case_id: str) -> list[dict]:
    """Returns activities for a case with their status (en_progreso, pausada, etc.)."""
```

---

### 5. `get_upcoming_appointments` *(lawyer-facing, authenticated)*
**Purpose:** Give the agent awareness of the lawyer's calendar.

```python
def get_upcoming_appointments(tasker_id: str, days_ahead: int = 7) -> list[dict]:
    """Returns appointments in the next N days."""
```

---

### 6. `search_legal_documents` *(future — RAG)*
**Purpose:** Search a knowledge base of legal documents, templates, or FAQs.

```python
def search_legal_documents(query: str, doc_type: str = None) -> list[dict]:
    """Vector search over uploaded legal documents. Returns relevant excerpts."""
```

---

## Lambda File Structure

```
mcp_server/
  handler.py           # Lambda entry point — routes MCP requests to tools
  tools/
    lawyer_search.py   # search_lawyers, get_lawyer_profile
    case_tools.py      # get_open_cases, get_case_activities
    calendar_tools.py  # get_upcoming_appointments
    legal_docs.py      # search_legal_documents (future)
  db/
    mongo.py           # MongoDB Atlas connection (reuse same URI as node_api)
    supabase.py        # Supabase client for vector search
    embeddings.py      # text-embedding-004 (Google) or text-embedding-3-small (OpenAI)
  requirements.txt
  serverless.yml       # or SAM template.yaml for Lambda deploy
```

---

## Lambda Handler Pattern

```python
# handler.py
import json
from tools.lawyer_search import search_lawyers, get_lawyer_profile
from tools.case_tools import get_open_cases

TOOLS = {
    "search_lawyers": search_lawyers,
    "get_lawyer_profile": get_lawyer_profile,
    "get_open_cases": get_open_cases,
}

def lambda_handler(event, context):
    body = json.loads(event.get("body", "{}"))
    tool_name = body.get("tool")
    params = body.get("params", {})

    if tool_name not in TOOLS:
        return {"statusCode": 404, "body": json.dumps({"error": "Unknown tool"})}

    result = TOOLS[tool_name](**params)
    return {
        "statusCode": 200,
        "body": json.dumps({"result": result}),
    }
```

For proper MCP protocol compliance, use the `mcp` Python SDK:
```
pip install mcp
```

---

## Supabase Vector DB Setup

Since you already have Supabase running, enable `pgvector`:

```sql
-- Run in Supabase SQL editor
create extension if not exists vector;

create table lawyer_embeddings (
  user_id text primary key,
  name text,
  about text,
  location text,
  plan text,
  embedding vector(768)  -- 768 for Google text-embedding-004
);

create index on lawyer_embeddings
  using ivfflat (embedding vector_cosine_ops)
  with (lists = 100);
```

Search query:
```sql
select user_id, name, about, location, plan,
       1 - (embedding <=> $1::vector) as similarity
from lawyer_embeddings
order by embedding <=> $1::vector
limit 5;
```

**Backfill:** When you deploy, run a one-time script to embed all existing lawyer profiles and insert into this table. After that, embed on every profile create/update (hook into the `taskerController.js` `updateProfile` endpoint).

---

## API Gateway Setup

| Setting | Value |
|---------|-------|
| Type | HTTP API (not REST API — simpler, cheaper) |
| Auth | API Key (`x-api-key` header) — only the agent_api should know this key |
| URL | `https://<id>.execute-api.<region>.amazonaws.com/prod/mcp` |
| Method | POST |
| Timeout | 29s (Lambda max for sync calls) |

Keep the Lambda URL **private** — it should never be called from the frontend directly, only from your `agent_api` service.

---

## What Still Needs to Be Built

| Item | Status |
|------|--------|
| Lambda handler scaffold | Started (you have Python + Lambda) |
| Supabase pgvector table + index | Needs to be created |
| Embedding pipeline (embed lawyer profiles) | Not started |
| `search_lawyers` tool | Not started |
| `get_lawyer_profile` tool | Not started |
| `get_open_cases` / `get_case_activities` tools | Not started |
| `get_upcoming_appointments` tool | Not started |
| API Gateway HTTP API | Needs to be wired up |
| ADK → MCP connection in `agent_api` | Blocked on agent_api existing first |
| Backfill script (embed existing lawyer profiles) | Not started |

---

## Environment Variables for Lambda

```
MONGODB_URI=...           # Atlas URI (same as node_api)
SUPABASE_URL=...
SUPABASE_SERVICE_KEY=...  # service_role key (not anon) — Lambda is server-side
GOOGLE_API_KEY=...        # for text-embedding-004
MCP_API_KEY=...           # shared secret, validated in handler before running any tool
```
