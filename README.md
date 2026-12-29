# Research AI Agent

An autonomous research agent that takes a topic, searches the web, reads pages, records
findings, verifies each one against its own source, and writes a Markdown report. It runs
on a local LLM through [Ollama](https://ollama.com) — no API keys and no external LLM
service.

Progress is streamed to the browser over Server-Sent Events, so you watch the agent plan,
call tools and verify findings in real time rather than waiting for a final answer.

---

## How it works

The agent runs a tool-calling loop. At each step the model chooses a tool, the result is
fed back as a `tool` message, and the loop continues until enough findings are verified.

```
topic
  |
  v
[ search_web ]  ---> DuckDuckGo HTML endpoint, parsed with BeautifulSoup
  |
  v
[ read_webpage ] --> body text, truncated to 1200 chars to protect the context window
  |
  v
[ add_research_note ] --> {source, finding, evidence} held in an in-memory store
  |
  v
[ verify_finding ] --> a second LLM pass checks the finding against its evidence
  |
  v
report written in Markdown from verified notes only
```

### Loop control

A tool-calling loop fails in predictable ways, so the agent has three guards:

| Guard | Behaviour |
|---|---|
| **Target met** | Stops as soon as `TARGET_VERIFIED_NOTES` findings are verified |
| **Step-cap fallback** | Past step 6 with at least one verified finding, stops and writes the report |
| **No-tool turn** | If the model replies with prose instead of a tool call, the latest note is verified and the model is prompted to continue |

Webpage output is hard-truncated before it re-enters the message history, which is what
keeps a long page from blowing the context window.

### Verification

A finding is never trusted because the model asserted it. `verify_finding` makes a
separate LLM call that checks the claim against the captured evidence, and only verified
notes reach the report. `mark_note_verified` falls back to substring matching so a
slightly reworded finding still matches the note it came from.

---

## Stack

| Layer | Choice |
|---|---|
| API | FastAPI, with a `lifespan` context manager |
| Streaming | Server-Sent Events via `StreamingResponse` |
| Concurrency | `run_in_threadpool` / `asyncio.to_thread`, so the blocking LLM call never stalls the event loop |
| LLM | Ollama, `qwen3:4b`, local |
| Scraping | `requests` + BeautifulSoup |
| Validation | Pydantic schemas |
| Frontend | Plain HTML/CSS/JS, no framework |

---

## Running it

Requires [Ollama](https://ollama.com) installed and running.

```bash
ollama pull qwen3:4b

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

uvicorn main:app --reload
```

Open <http://localhost:8000>.

### Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/` | Frontend |
| `GET` | `/health` | Health check |
| `POST` | `/chat` | Run the agent, return the finished report |
| `GET` | `/research?topic=...` | Run the agent, stream progress as SSE |

---

## Notes and limits

- Findings live in an in-memory list, so they do not survive a restart. A database would
  be the next step.
- Search uses DuckDuckGo's HTML endpoint, which is unofficial and can rate-limit.
- `CORSMiddleware` is set to `allow_origins=["*"]` for local development. Restrict it
  before exposing this anywhere.
- Report quality is bounded by a 4B parameter model. A larger one via `MODEL` in
  `agent.py` and `tools.py` gives noticeably better synthesis.
