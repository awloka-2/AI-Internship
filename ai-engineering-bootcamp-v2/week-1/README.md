# Week 1 — `/ask` Demo (5 stages)

Build a typed LLM endpoint step by step. Each stage is a standalone FastAPI app you can run and compare; `main.py` is the full system with all five combined.

| Stage | File | What it adds |
|-------|------|--------------|
| 1 | `serve_stage1.py` | Bare `/ask` — string answer + `tokens_used` |
| 2 | `serve_stage2.py` | Structured output via Pydantic + `completions.parse` |
| 3 | `serve_stage3.py` | Validation guardrail + retry (`force_bad` demo knob) |
| 4 | `serve_stage4.py` | Per-request `model` override + `latency_ms` |
| 5 | `serve_stage5.py` / `main.py` | Full system + `cost_usd` readout |

**Full-system response shape:**

```json
{
  "answer": { "answer": "…", "confidence": 0.95, "sources_needed": false },
  "tokens_used": 147,
  "model": "gpt-4o-mini",
  "latency_ms": 1165,
  "cost_usd": 0.000046
}
```

---

## 1. Local setup

You need Python 3.10+ and an [OpenAI API key](https://platform.openai.com/api-keys) on an account with billing credit (a key with no credit returns `429 — You have no credits remaining`).

All commands run from this folder (`ai-engineering-bootcamp-v2/week-1`).

### Windows (PowerShell)

```powershell
python -m venv .venv
Set-ExecutionPolicy -Scope Process Bypass -Force   # allow the activate script in this window
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

> To skip the `Set-ExecutionPolicy` line in future windows, run once:
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned -Force`

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

### Add your API key

Open `.env` (in this folder — every server loads it from here) and paste your key after the `=`, with no spaces or quotes:

```
OPENAI_API_KEY=sk-...
```

`.env` and `.venv/` are in `.gitignore` and will never be committed.

---

## 2. Run locally

Activate the venv first (`(.venv)` should appear in your prompt). Run one server at a time on port 8000:

```bash
uvicorn main:app --host 127.0.0.1 --port 8000 --reload          # full system
uvicorn serve_stage1:app --host 127.0.0.1 --port 8000 --reload  # or any single stage
```

Open **http://127.0.0.1:8000/docs** → `POST /ask` → **Try it out** → **Execute**.

> `GET /` returns `404 Not Found` — that's expected. The only route is `POST /ask`; use `/docs` in a browser.

### Smoke-test all five stages

Starts each stage on a free port and checks its response (makes a handful of real OpenAI calls, < $0.01 total):

```bash
python test_all_stages.py
```

Expected ending: `5/5 stages passed`.

---

## 3. Call the API

### PowerShell

```powershell
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8000/ask" -ContentType "application/json" -Body '{"question": "What is RAG in one sentence?", "model": "gpt-4o-mini"}' | ConvertTo-Json -Depth 5
```

Or with curl (note `curl.exe`, and `\"` inside the JSON):

```powershell
curl.exe -s -X POST http://127.0.0.1:8000/ask -H "Content-Type: application/json" -d '{\"question\": \"What is RAG in one sentence?\", \"model\": \"gpt-4o-mini\"}'
```

### macOS / Linux

```bash
curl -s -X POST http://127.0.0.1:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "What is RAG in one sentence?", "model": "gpt-4o-mini"}'
```

### Request fields

| Field | Required | Default | Notes |
|-------|----------|---------|-------|
| `question` | yes | — | The question to answer |
| `model` | no | `gpt-4o` | Priced models: `gpt-4o`, `gpt-4o-mini`, `o3-mini` |
| `force_bad` | no | `false` | Stage 3+ demo: first attempt returns malformed output on purpose |

### The guardrail (`force_bad`)

Send `"force_bad": true` to watch the guardrail work. The first attempt asks the model for invalid output (`confidence: "very high"` instead of a number); Pydantic validation rejects it, the server **retries once** with structured output, and you still get a valid `200` response. If the retry also failed, the API returns a controlled **`502`** with `"Model response failed schema validation after retry"` — it never passes malformed data through. `force_bad` only affects the request that sets it.

---

## 4. Streamlit demo UI

Interactive page with a tab per stage:

```bash
streamlit run demo_page.py        # Windows without activating: .\.venv\Scripts\streamlit.exe run demo_page.py
```

1. Open **http://localhost:8501**.
2. In the left sidebar, set **API base URL** to `http://127.0.0.1:8000` (local server running) or your Render URL, and press Enter.
3. Pick a tab, type a question, click **Run test**. Use **Demo 5: Cost readout** to see `cost_usd`.

---

## 5. Deploy to Render

1. Push this repo (or your fork) to GitHub. Confirm `.env` is **not** in it.
2. On [render.com](https://render.com): **New → Web Service** → connect the repo.
3. Settings:

   | Setting | Value |
   |---------|-------|
   | Root Directory | `ai-engineering-bootcamp-v2/week-1` |
   | Runtime | Python 3 |
   | Build Command | `pip install -r requirements.txt` |
   | Start Command | `uvicorn main:app --host 0.0.0.0 --port $PORT` |

4. **Environment** → add `OPENAI_API_KEY` = your key.
5. **Deploy**. When the log says *Your service is live*, open `https://<your-service>.onrender.com/docs`.

**Troubleshooting**

| Symptom | Cause / fix |
|---------|-------------|
| `requirements.txt` not found | Root Directory is not set to `ai-engineering-bootcamp-v2/week-1` |
| `GET / 404 Not Found` in logs | Normal — there's no home page. Use `/docs` or `POST /ask` |
| `500` on `/ask`, log shows `429 … no credits` | Add billing credit to your OpenAI account |
| First request takes 30–60 s | Free instances sleep after ~15 min idle; the first call wakes it |

> ⚠️ The deployed endpoint has no authentication — anyone with the URL can spend your OpenAI credit. Keep the URL private and suspend the service when you're done.

---

## Project layout

```
week-1/
├── main.py              # Full system (stages 1–5 combined)
├── serve_stage1.py … serve_stage5.py
├── demo_page.py         # Streamlit test UI
├── test_all_stages.py   # Automated stage smoke tests
├── requirements.txt
├── .env.example         # Copy to .env and add your key
└── .gitignore
```
