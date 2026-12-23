# LexOne AI Agent — Documentation

## Status

**Live endpoint (use this):** `POST https://api.lex-one.online/web/api/v1/lawyers/agent`, implemented in
`node_api/src/controllers/web/agentController.js`. Web, iOS and Android all call it. The request
and response contract is in [../../LexOneWeb-API/Endpoints.md](../../LexOneWeb-API/Endpoints.md#ai-lawyer-agent-chat).

The rest of this document is a **future design** for a separate `agent_api/` service, which has not
been built. The `/agent/chat` path mentioned below does **not** exist; do not call it from clients.

---

## What the Agent Needs to Do

1. **Lawyer search** — user describes their legal problem in natural language, agent returns ranked lawyer profiles
2. **Conversational context** — multi-turn chat (user can refine: "only in CDMX", "under $1000/hr", etc.)
3. **Case Q&A** (future) — lawyer asks questions about their cases, agent pulls from MCP server tools
4. **Legal FAQ** (future) — answer general legal questions grounded in Mexican law documents

---

## Framework: Google ADK

Google Agent Development Kit (ADK) is the recommended framework. It's Python-based, supports Gemini models natively, has built-in session/memory management, and can connect to MCP servers as tool sources.

Install: `pip install google-adk`
Docs: https://google.github.io/adk-python/

---

## Patterns

### Pattern 1 — ADK + FastAPI on EC2 (Recommended for LexOne)

Run ADK inside a FastAPI app as a Docker container on the same EC2 instance as `node_api` and `web_src`.

```
agent_api/
  main.py          # FastAPI app, mounts ADK runner
  agent.py         # ADK agent definition, tools, system prompt
  tools/
    lawyer_search.py   # calls MongoDB / MCP vector search
    case_lookup.py     # calls node_api or MongoDB directly
  requirements.txt
  Dockerfile
  .env              # GOOGLE_API_KEY, MONGODB_URI, MCP_URL
```

```python
# agent.py
from google.adk.agents import Agent
from google.adk.tools import FunctionTool

agent = Agent(
    name="lexone_assistant",
    model="gemini-2.0-flash",
    instruction="""You are LexOne's legal assistant. Help users find the right lawyer
    and answer questions about legal services in Mexico. Always respond in the same
    language the user writes in (Spanish or English).""",
    tools=[lawyer_search_tool, case_lookup_tool],
)
```

```python
# main.py
from fastapi import FastAPI
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService

app = FastAPI()
session_service = InMemorySessionService()
runner = Runner(agent=agent, session_service=session_service)

@app.post("/agent/chat")
async def chat(body: ChatRequest):
    response = await runner.run_async(
        user_id=body.user_id,
        session_id=body.session_id,
        message=body.message,
    )
    return {"reply": response.text, "session_id": response.session_id}
```

**Port:** `8080` (internal). Exposed via nginx as `agent.lex-one.online` or proxied at `/agent/` from the main API domain.

**Pros:**
- Full control over the container and dependencies
- Same infra as everything else (EC2 + ECR + Docker Compose)
- ADK session service handles conversation history out of the box
- Easy to add MCP tools via ADK's built-in MCP client
- Cheapest option — no extra cloud services

**Cons:**
- You manage scaling (if traffic spikes, EC2 is the bottleneck)
- InMemorySessionService loses sessions on container restart (see Session Storage section below)

---

### Pattern 2 — ADK + Cloud Run (Serverless)

Deploy the same FastAPI+ADK container to Google Cloud Run instead of EC2.

**Pros:**
- Auto-scales to zero (free when idle), scales up under load
- No server management
- Native integration with Vertex AI and Google's managed session storage

**Cons:**
- Cold starts (first request after idle is slow, ~1-3s)
- Adds a second cloud provider (you're already on AWS) — more billing accounts, more IAM to manage
- Slightly higher latency from AWS → GCP calls if node_api needs to call the agent

---

### Pattern 3 — Vertex AI Agent Builder (Fully Managed)

Google's no-code/low-code agent platform built on ADK under the hood.

**Pros:**
- Zero infra management
- Built-in grounding with Google Search
- Enterprise support

**Cons:**
- Least flexible — hard to do custom tool logic or custom auth
- Most expensive at scale
- Overkill for LexOne's current size

---

## Recommendation

**Go with Pattern 1 (EC2 + Docker).** Your infra is already there, the CI/CD pipeline already pushes to ECR and deploys via docker-compose, and ADK handles the complexity you'd otherwise build yourself (session management, tool routing, streaming).

Add a third service to `deploy/`:
```yaml
# deploy/lexone-agent/docker-compose.yml
services:
  lexone-agent:
    image: <aws_account_id>.dkr.ecr.<region>.amazonaws.com/lexone-agent:latest
    restart: always
    ports:
      - "8080:8080"
    env_file: .env
```

Add to nginx:
```nginx
location /agent/ {
    proxy_pass http://localhost:8080/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
}
```

---

## Session Storage (Conversation Memory)

ADK's `InMemorySessionService` works fine for dev but loses context on restart. For production, swap it for a persistent session store:

**Option A — DynamoDB session service** (stays in AWS):
```python
# Custom session service backed by DynamoDB
# Store: {session_id, user_id, messages: [...], summary: "..."}
```

**Option B — Supabase session service** (you already have Supabase set up):
```python
# Store sessions in a `agent_sessions` table in your Supabase project
```

ADK lets you implement a custom `BaseSessionService` — just implement `get_session()` and `save_session()`.

---

## Port & Security

| Service       | Internal port | Exposed as                        |
|---------------|---------------|-----------------------------------|
| node_api      | 3000          | api.lex-one.online (nginx)        |
| web_src       | 80            | lex-one.online (nginx)            |
| **agent_api** | **8080**      | **/agent/ path or agent.lex-one.online** |

- Do NOT expose port 8080 directly in EC2 security groups. Route through nginx with TLS.
- Add `Authorization: Bearer <token>` validation in FastAPI — the node_api should pass the user's JWT when calling the agent, and the agent verifies it before responding.

---

## Wiring into the Frontend

**Current flow (fake):**
`FindLawyers.js` → `simulateAiLawyerMatch()` → fake delay → fake results

**Target flow:**
`FindLawyers.js` → `POST /agent/chat` → agent_api → Gemini + tools → real lawyer results

The swap point is `web_src/src/utils/aiLawyerMatch.js` — replace `simulateAiLawyerMatch` with an axios call:
```js
const res = await axios.post(`${process.env.REACT_APP_BASE_URL}/agent/chat`, {
    user_id: user_info.user_id,
    session_id: this.state.session_id,
    message: userMessage,
}, authConfig);
```

---

## Environment Variables Needed

```
GOOGLE_API_KEY=...          # Gemini API key (Google AI Studio or Vertex)
MONGODB_URI=...             # Same Atlas URI as node_api (or read-only replica)
MCP_SERVER_URL=...          # URL of your Lambda MCP server (see mcp-future-design.md)
AGENT_SECRET=...            # Shared secret for node_api → agent_api auth
```
