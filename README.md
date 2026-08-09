# SAP Fiori MCP Agent — Python

A self-hosted browser-automation agent in Python. One prompt drives many
Playwright browser actions through the perceive → decide → act → verify loop,
powered by Azure OpenAI and the Playwright MCP server. Tuned for SAP Fiori
(ref-first targeting). Full feature parity with the Node version, including all
Power Automate / Dataverse / email-confirmation / polling integrations.

Stack: **FastAPI + uvicorn**, **openai** (AsyncOpenAI), **mcp** (StreamableHTTP
client), **httpx**.

## Important: the MCP server is still Node

`@playwright/mcp` is a Node package — there is no separate Python build of it.
The Python agent connects to it over HTTP exactly like the Node agent did. So you
need **both** Node (to run the MCP server) and Python (to run the agent) on your
machine or in the container. The Dockerfile handles this for you.

## The eight hardening disciplines (parity with Node)

| Discipline | Implementation |
|---|---|
| Correct tool selection | MCP tools discovered at runtime → Azure function schemas; `parallel_tool_calls=False` |
| Proper click targeting | Ref-first system prompt: snapshot → act by `ref`; screenshots for verification only |
| Argument correctness | Required-field validation against each tool's JSON Schema |
| Automatic retry | Playwright auto-wait + MCP session reconnect + model-level error feedback + no-repeat guard |
| Vision | Screenshots stripped from text, re-fed as real `image_url` messages |
| Long-run stability | Older tool results trimmed (`KEEP_LAST_TOOL_RESULTS`) |
| Model portability | Retries without `temperature` if the deployment rejects it |
| Bug-free status path | Clean status-check branch |

## Run locally

Prereqs: **Python 3.10+** and **Node 18+**.

```bash
python -m venv .venv
# Windows:  .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env         # fill in Azure endpoint, key, deployment
```

Two terminals:

```bash
# terminal 1 — the Playwright MCP server (Node)
npx -y @playwright/mcp@latest --headless --browser chromium --port 8080

# terminal 2 — the Python agent
python server.py
```

The first MCP run downloads Chromium (one-time). The agent starts on
`http://localhost:3600`.

## Test it

```bash
curl http://localhost:3600/api/health
# expect "mcpConnected": true (after the first request) and loadedMcpTools > 0

curl -X POST http://localhost:3600/api/chat \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Go to https://example.com and tell me the page heading"}'
```

FastAPI also gives you interactive docs at `http://localhost:3600/docs`
(note: if the `public/` static mount is active at `/`, use `/docs` directly).

Then swap in your SAP Fiori prompt (include the launchpad URL and, if needed,
credentials, since the agent starts on a fresh browser).

## Test-agent UI (the main way to use it)

Open **http://localhost:3600** in a browser. You get a test console:

- a prompt box (Ctrl/Cmd+Enter to run),
- a live **Steps** timeline that streams each browser action as it happens
  (model turns, tool calls, results, errors),
- a **Screenshots** tab showing what the agent captured,
- an **Answer** tab with the final result, and a **Raw** tab with the full JSON,
- a header status light showing MCP connection, model, and tool count.

It streams from `POST /api/stream` (Server-Sent Events) and automatically falls
back to the blocking `POST /api/chat` if streaming isn't available. Type a prompt,
hit Run, and watch it execute through Playwright MCP end to end.

## Endpoints

- `POST /api/stream` `{ "prompt": "..." }` → SSE stream of live steps, then a
  `final` event with the answer. Used by the UI.
- `POST /api/chat`  `{ "prompt": "..." }` → `{ answer, toolSteps, screenshots, ... }`
  (blocking; returns everything at once)
- `GET  /api/health`
- `POST /api/reset`
- `POST /api/email-option-result` (legacy Power Automate callback)
- `GET  /api/email-option-result`

## Run with Docker

```bash
docker build -t sapfiori-agent-py:latest .
docker run -p 3600:3600 --env-file .env sapfiori-agent-py:latest
```

Give the container at least **1 vCPU / 2 GB RAM** — headless Chromium needs it.

## Deploy to Azure Container Apps

```bash
az acr create -g <rg> -n <acrName> --sku Basic
az acr login -n <acrName>
docker build -t <acrName>.azurecr.io/sapfiori-agent-py:1.0 .
docker push <acrName>.azurecr.io/sapfiori-agent-py:1.0

az containerapp env create -g <rg> -n sapfiori-env -l <region>

az containerapp create \
  -g <rg> -n sapfiori-agent-py \
  --environment sapfiori-env \
  --image <acrName>.azurecr.io/sapfiori-agent-py:1.0 \
  --registry-server <acrName>.azurecr.io \
  --target-port 3600 --ingress external \
  --cpu 1.0 --memory 2.0Gi \
  --min-replicas 1 --max-replicas 3 \
  --secrets azure-key=<AZURE_OPENAI_API_KEY> \
  --env-vars \
    AZURE_OPENAI_ENDPOINT=<endpoint> \
    AZURE_OPENAI_API_KEY=secretref:azure-key \
    AZURE_OPENAI_DEPLOYMENT=gpt-4o \
    MCP_URL=http://localhost:8080/mcp \
    MAX_AUTOMATION_STEPS=80 \
    FEED_SCREENSHOTS=true
```

Notes:
- **Sizing:** 1 vCPU / 2 GB per replica is the practical floor for headless Chromium.
- **Concurrency:** the agent serializes runs with an `asyncio.Lock` because one
  browser is shared per process. For parallel isolated runs, scale replicas (with
  ingress session affinity) or run one browser context per request.
- **Long polling:** if `POLL_CONFIRMATION_ENABLED=true`, prefer the fire-and-poll
  pattern (Flow 2 returns 200 immediately; check status separately) — Container
  Apps ingress times out around 240s.
- **Two-container option:** drop the `npx @playwright/mcp` part from the Dockerfile
  CMD (leave `python3 server.py`) and run the MCP server as a second container in
  the same app; they share `localhost`.

## Node vs Python — what's different

Functionally identical. The only differences are ecosystem: Express→FastAPI,
`fetch`→httpx, the Node MCP SDK→the Python `mcp` SDK, and the loop is `async`
throughout with a run lock. Same endpoints, same request/response shapes, same
env vars, same hardening.
