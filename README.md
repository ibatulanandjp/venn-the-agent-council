# venn · Agent Council

> **Put your hardest decision in front of every version of you.**

venn convenes a council of AI agents, each representing a different perspective on
your life — a mentor, a sarcastic friend, your 18-year-old self, your scared
parents, and more. They hold a **fluid, sequential debate** where each voice reacts
to what the last one said, and the council chair delivers a concrete verdict: a
clear decision, conditions, a 24-hour first move, and the single fact that would
flip everything.

Built for the **Gemini AI Hackathon @ Google Japan, June 27 2026**.

---

## 🎬 Demo

Pick a dilemma. Select your council. Watch them argue — with distinct voices — then
act on the verdict.

Default demo dilemma: *"Is it time I start my own business?"*

---

## 🧱 Architecture

```
Browser
  │
  │  POST /run  { question, memory, userContext, agents }
  ▼
Frontend — React + Vite + TS       (Cloud Run / nginx)
  │
  │  { beats[], verdict, alignment[] }
  ▼
Backend — ADK FastAPI              (Cloud Run / uvicorn)
  └── CouncilOrchestrator  (custom ADK BaseAgent)
        │
        ├── Round 1 OPENING  ──sequential──► each voice sees the running transcript
        ├── Round 2 CLASH    ──sequential──► each voice reacts to what was just said
        ├── Moderator VERDICT ─────────────► decision + conditions + firstMove + flipRisk
        │                                    + alignment[] (agreement 0-100 per voice)
        └── TTS (parallel)  ───────────────► per-beat audio via Gemini TTS
              │
              └── Vertex AI — Gemini 3.5 Flash  (debate + moderator JSON)
                  Gemini TTS                    (per-voice audio)

The same orchestrator is also deployable to Vertex Agent Engine (Agent Runtime).
```

### Shared contract

```json
{
  "beats": [
    {
      "label": "Opening | Rebuttal | Verdict",
      "speaker": "Mentor",
      "text": "…",
      "audioBase64": "…",
      "audioMimeType": "audio/wav",
      "voice": "Kore"
    }
  ],
  "verdict": {
    "decision": "…",
    "conditions": "…",
    "firstMove": "…",
    "flipRisk": "…"
  },
  "alignment": [
    { "agent": "Mentor", "agreement": 85, "keyConcerns": "…" }
  ]
}
```

### Project layout

```
venn-the-agent-council/
├── src/                          # Frontend (React + Vite + TypeScript)
│   ├── App.tsx                   # Screens: profile → decision → deliberation → verdict
│   ├── Landing.tsx               # Landing front door
│   ├── councilService.ts         # Backend contract, payload builder, transcription
│   ├── App.css / Landing.css     # Styles
│   └── assets/personas/          # Persona avatar images
│
├── adk/                          # Backend (FastAPI + Google ADK)
│   ├── main.py                   # App entry: /run  /sessions  /healthz  /transcribe
│   ├── requirements.txt          # Python deps (google-adk[db])
│   ├── Dockerfile                # Backend image (uvicorn)
│   └── agent_council/
│       ├── agent.py              # Exports root_agent → CouncilOrchestrator
│       ├── orchestrator.py       # BaseAgent: sequential rounds + TTS pass
│       ├── personas.py           # Opening / clash / moderator prompt builders
│       ├── voices.py             # speak(), moderate(), synthesize_speech()
│       ├── schema.py             # Dataclasses + request parsing + to_json()
│       ├── cache.py              # Demo-safety cached run (COUNCIL_FORCE_CACHE)
│       ├── requirements.txt      # Agent Engine deploy deps
│       └── counselors/           # Persona markdown + De Bono thinking hats
│           ├── counselor.py      # get_counselor(hat, persona) → composed prompt
│           ├── personas/         # mentor.md  buddy.md  eighteen.md …
│           └── hats/             # white.md  black.md  red.md …
│
├── scripts/                      # One-command GCP setup and deploy
│   ├── gcp-setup.sh              # Enable APIs + grant Vertex IAM to Cloud Run SA
│   ├── gcp-common.sh             # Shared helpers (project, region, service names)
│   ├── deploy-gcp.sh             # Deploy both services
│   ├── deploy-adk.sh             # Deploy backend only
│   ├── deploy-web.sh             # Deploy frontend only (auto-wires ADK URL)
│   ├── cloudbuild-web.yaml       # Cloud Build config for frontend (passes VITE_ args)
│   └── verify-gcp.sh             # Smoke-test deployed services
│
├── Dockerfile                    # Frontend image (Vite build → nginx)
├── nginx.conf                    # SPA routing config
├── .env.example                  # Template — copy to .env / .env.local
└── package.json                  # npm scripts (dev, build, gcp:*)
```

### Council voices

| ID | Name | Seat | Thinking hat (Round 1 / Round 2) |
|---|---|---|---|
| `mentor` | Mentor | Calm strategy | White (facts) / Black (critique) |
| `buddy` | Sarcastic buddy | Social reality | White / Black |
| `eighteen` | 18-year-old you | Raw ambition | White / Black |
| `failed` | Failed future you | Risk memory | White / Black |
| `millionaire` | Millionaire you | Upside | White / Black |
| `parents` | Scared parents | Care and fear | White / Black |
| wildcard | Custom (any name) | User-defined tone + stance | Payload-based |

---

## 🚀 Google technology stack

| Product | Role |
|---|---|
| **Gemini 3.5 Flash** | Debate lines, moderator verdict, transcription |
| **Gemini TTS** (`gemini-2.5-flash-preview-tts`) | Per-voice synthesized audio |
| **Google ADK** (Agent Development Kit) | Custom `BaseAgent` orchestrator, FastAPI serving |
| **Vertex AI** | Model endpoint (`global`) + Agent Engine (Agent Runtime) |
| **Cloud Run** | Frontend (nginx) + backend (uvicorn) hosting |
| **Cloud Build** | Container image build for the frontend |

---

## 🏃 Running locally

### Prerequisites

- [Node.js 20+](https://nodejs.org/)
- [Python 3.11+](https://python.org/)
- A Google Cloud project with billing enabled, **or** a Gemini API key

### 1 · Clone and install

```bash
git clone https://github.com/ibatulanandjp/venn-the-agent-council.git
cd venn-the-agent-council
npm install                         # frontend deps
python3 -m venv .venv
.venv/bin/pip install -r adk/requirements.txt   # backend deps
```

### 2 · Configure credentials

Copy the template:

```bash
cp .env.example .env.local          # Vite reads this
cp .env.example adk/.env            # ADK backend reads this
```

**Option A — Gemini API key** *(simplest, no gcloud needed)*

```env
# .env.local
VITE_GEMINI_API_KEY=your_gemini_api_key
```

This runs the debate via the frontend directly. TTS and transcription are skipped
(fallback to silence / no transcription).

**Option B — Vertex AI** *(full feature set including TTS)*

```bash
gcloud auth login
gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID
```

```env
# adk/.env
GOOGLE_CLOUD_PROJECT=your-gcp-project-id
GOOGLE_GENAI_USE_VERTEXAI=True
GOOGLE_CLOUD_LOCATION=global
AGENT_COUNCIL_MODEL=gemini-3.5-flash
AGENT_COUNCIL_TTS_MODEL=gemini-2.5-flash-preview-tts

# .env.local  (tells the frontend to call the local backend)
VITE_ADK_API_URL=http://127.0.0.1:8080
```

### 3 · Start

```bash
# Terminal 1 — backend
cd adk && ../.venv/bin/python main.py       # runs on :8080

# Terminal 2 — frontend
npm run dev                                  # runs on :5173
```

Open **http://localhost:5173**.

---

## ☁️ Deploying to Google Cloud

### One-time setup

```bash
export GOOGLE_CLOUD_PROJECT=your-gcp-project-id

npm run gcp:setup      # enables APIs + grants Vertex AI role to Cloud Run SA
```

### Deploy

```bash
npm run gcp:deploy     # deploys backend, then frontend (auto-wires the backend URL)
```

Or separately:

```bash
npm run gcp:deploy:adk   # backend only
npm run gcp:deploy:web   # frontend only (fetches backend URL from Cloud Run)
```

### Verify

```bash
npm run gcp:verify
```

### Optional overrides (export before deploying)

| Variable | Default | Purpose |
|---|---|---|
| `CLOUD_RUN_REGION` | `us-central1` | Cloud Run region |
| `GOOGLE_CLOUD_LOCATION` | `global` | Vertex model endpoint location |
| `AGENT_COUNCIL_MODEL` | `gemini-3.5-flash` | Debate + moderator model |
| `AGENT_COUNCIL_TTS_MODEL` | `gemini-2.5-flash-preview-tts` | TTS model |
| `AGENT_COUNCIL_TTS_ENABLED` | `true` | Set `false` to disable TTS |
| `ADK_CLOUD_RUN_SERVICE` | `venn-backend` | Backend service name |
| `WEB_CLOUD_RUN_SERVICE` | `venn-frontend` | Frontend service name |

### Decommissioning

To remove all Cloud Run resources and stop charges:

```bash
export GOOGLE_CLOUD_PROJECT=your-gcp-project-id
export CLOUD_RUN_REGION=us-central1

# Delete Cloud Run services
gcloud run services delete venn-backend  --region $CLOUD_RUN_REGION --project $GOOGLE_CLOUD_PROJECT --quiet
gcloud run services delete venn-frontend --region $CLOUD_RUN_REGION --project $GOOGLE_CLOUD_PROJECT --quiet

# Delete Agent Engine (if deployed)
# Replace AGENT_ENGINE_ID with yours from:
#   gcloud ai reasoning-engines list --region $CLOUD_RUN_REGION --project $GOOGLE_CLOUD_PROJECT
gcloud ai reasoning-engines delete AGENT_ENGINE_ID --region $CLOUD_RUN_REGION --project $GOOGLE_CLOUD_PROJECT --quiet

# Optional: remove the container images from Artifact Registry
gcloud artifacts docker images delete \
  ${CLOUD_RUN_REGION}-docker.pkg.dev/${GOOGLE_CLOUD_PROJECT}/cloud-run-source-deploy/venn-backend \
  --quiet
gcloud artifacts docker images delete \
  ${CLOUD_RUN_REGION}-docker.pkg.dev/${GOOGLE_CLOUD_PROJECT}/cloud-run-source-deploy/venn-frontend \
  --quiet
```

---

## 🔑 Environment reference

### Backend (`adk/.env`)

| Variable | Required | Description |
|---|---|---|
| `GOOGLE_CLOUD_PROJECT` | Yes (Vertex) | GCP project ID |
| `GOOGLE_GENAI_USE_VERTEXAI` | Yes (Vertex) | Set `True` to use Vertex |
| `GOOGLE_CLOUD_LOCATION` | No | Vertex location (default `global`) |
| `GOOGLE_API_KEY` | Alt to Vertex | Gemini API key for local dev |
| `AGENT_COUNCIL_MODEL` | No | Debate model (default `gemini-3.5-flash`) |
| `AGENT_COUNCIL_TTS_MODEL` | No | TTS model |
| `AGENT_COUNCIL_TTS_ENABLED` | No | `true` / `false` (default `true`) |
| `AGENT_COUNCIL_TRANSCRIBE_MODEL` | No | Transcription model |
| `SESSION_SERVICE_URI` | No | SQLite URI for ADK sessions |
| `ADK_ALLOW_ORIGINS` | No | CORS origins (comma-separated) |
| `COUNCIL_FORCE_CACHE` | No | `1` to always replay demo cache |

### Frontend (`.env.local`)

| Variable | Required | Description |
|---|---|---|
| `VITE_ADK_API_URL` | Recommended | Backend URL (`http://127.0.0.1:8080` locally) |
| `VITE_GEMINI_API_KEY` | Alt to ADK | Direct Gemini key (no backend required) |

---

## 🔬 Technical deep-dive

### How the orchestrator works

`CouncilOrchestrator` is a custom ADK `BaseAgent`. The ADK framework calls
`_run_async_impl(ctx)`, which:

1. **Parses the request** from `ctx.user_content` — a JSON string containing
   `question`, `memory`, `userContext[]`, and `agents[]` (name, seat, tone,
   stance, line).
2. **Runs the sequential debate** (see below).
3. **Yields a single `Event`** with `invocation_id` and `branch` set from the
   context (required by the Vertex Session Service for managed Agent Runtime).

```python
# adk/agent_council/orchestrator.py (simplified)

class CouncilOrchestrator(BaseAgent):
    async def _run_async_impl(self, ctx) -> AsyncGenerator[Event, None]:
        request = parse_request(user_text(ctx))
        result  = await self.deliberate(request)
        result  = await self.add_audio(result, request)
        yield Event(
            author=self.name,
            invocation_id=ctx.invocation_id,
            branch=ctx.branch,
            content=Content(role="model", parts=[Part(text=result.to_json())]),
        )
```

### Sequential debate rounds

Each round is **sequential** (not parallel) so every voice reads the running
transcript and genuinely reacts to the previous speaker:

```
Round 1 — OPENING (White hat: facts and data)
  for persona in council:
      prompt = opening_prompt(persona, request, transcript_so_far)
      line   = await speak(prompt)          # Gemini 3.5 Flash, thinking_budget=0
      beats.append(Beat("Opening", persona.name, line))

Round 2 — CLASH (Black hat: critique and risk)
  for persona in council:
      prompt = clash_prompt(persona, request, transcript_so_far)
      line   = await speak(prompt)
      beats.append(Beat("Rebuttal", persona.name, line))

Verdict — MODERATOR (Blue hat: synthesis)
  ruling = await moderate(moderator_prompt(request, transcript, names))
  # returns JSON: { chairLine, decision, conditions, firstMove, flipRisk, alignment[] }
```

`thinking_budget=0` disables chain-of-thought on the short spoken lines. Without
it, reasoning tokens consume the token budget and the model returns empty text.
The moderator uses `max_output_tokens=1536` (needs room for the alignment array).

### Persona + thinking-hat composition

Built-in voices load from `counselors/personas/*.md` via `get_persona()`. The De
Bono thinking-hat overlay is appended from `counselors/hats/*.md` via `get_hat()`.
This produces a two-layer system prompt:

```
[persona card]          ← who the voice is, what it protects, its signature line
---
[thinking hat overlay]  ← what lens it uses this round (White = facts, Black = risk)
---
[situation]             ← the question, user context, and transcript so far
```

Wildcard seats skip the library and build directly from the payload fields.

### TTS — per-voice audio

After the debate text is complete, `add_audio()` runs TTS **in parallel** across
all beats using `asyncio.gather`. Each voice maps to a Gemini TTS voice name:

| Council voice | TTS voice | Delivery style |
|---|---|---|
| Mentor | Kore | calm, grounded, warm |
| Sarcastic buddy | Puck | fast, dry, sarcastic |
| 18-year-old you | Zephyr | young, bright, impatient |
| Failed future you | Charon | low, regretful |
| Millionaire you | Orus | confident, boardroom |
| Scared parents | Leda | worried, protective |
| Council chair | Kore | neutral, decisive |
| Wildcard | Tone-matched | mapped from `tone` field |

`synthesize_speech()` calls the Gemini TTS API, converts PCM audio
(`audio/L16;rate=24000`) to WAV, and returns it as a base64 string. The frontend
plays beats sequentially via the `Audio` API, waiting for `ended` before advancing
to the next beat.

### Backend API endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/apps/agent_council/users/{uid}/sessions/{sid}` | Create ADK session |
| `POST` | `/run` | Run the council; returns `[Event]` array |
| `POST` | `/transcribe` | Transcribe voice answer via Gemini multimodal |
| `GET` | `/healthz` | Health check |

`/run` is served by `get_fast_api_app()` from the ADK CLI and handles session
state via SQLite (local) or the Vertex Session Service (Agent Engine).

### Agent Engine (Vertex Agent Runtime)

The same `agent.py` can be deployed to Vertex Agent Engine with one command:

```bash
adk deploy agent_engine \
  --project $GOOGLE_CLOUD_PROJECT \
  --region  $CLOUD_RUN_REGION \
  --display_name "Venn Council" \
  adk/agent_council
```

The Agent Engine uses `stream_query()` instead of `/run`. The key difference that
required a fix: the managed session service enforces that every yielded `Event`
carries `invocation_id` and `branch` — which a custom `BaseAgent` must set
explicitly (the ADK's built-in `LlmAgent` does this automatically).

### Frontend state machine

The React app has five named screens managed by a single `screen` state:

```
profile  →  input  →  assembly  →  deliberating  →  verdict
 (once)    (home)    (council       (audio +          (card)
                      picker)       animations)
```

- **Profile** is shown once (or when "Edit profile" is clicked). Stored in
  `localStorage` as `venn-profile-v1`; sent as `memory` on every run.
- **Deliberating** drives the audio sequencer via a `useEffect` that watches
  `[councilResult, isGenerating, sessionStarted, screen]`. The `runSequence()`
  async loop shows each beat, plays its audio, waits for `ended`, then advances.
- **`stripCouncilAudio`** removes base64 audio before writing to `localStorage`
  to avoid bloating the stored state.

---

## 💡 Key design decisions

- **Sequential over parallel debate**: parallel fan-out is fast but every voice
  answers the same prompt blind, so they converge on the same point in different
  styles. Sequential lets each voice hear the previous speaker and genuinely react,
  producing a fluid discussion at the cost of ~2× latency.
- **De Bono thinking hats**: a structured creativity framework applied per-round.
  White (facts) grounds openings; Black (risks) sharpens the clash. The hats live
  in plain markdown and can be swapped without touching Python.
- **One contract, two runtimes**: the orchestrator satisfies both the Cloud Run
  judging requirement (FastAPI backend) and the Agent Runtime requirement (Vertex
  Agent Engine) without any code change between them.
- **`thinking_budget=0` for speed**: on Gemini 3 models, disabling chain-of-thought
  on the short spoken lines drops per-line latency from ~8s to ~1s. The moderator
  keeps its budget because the alignment array and structured JSON need more tokens.
- **Demo-safety cache**: `adk/agent_council/demo_cache.json` holds a known-good
  9-beat debate. Set `COUNCIL_FORCE_CACHE=1` to skip the model entirely and replay
  it instantly on stage.
- **Hardened moderator**: the moderator call retries once on failure (transient API
  errors), uses `json.JSONDecoder().raw_decode()` to tolerate trailing text after
  the JSON object, and fuzzy-matches alignment names (the model sometimes shortens
  "Sarcastic buddy" → "Buddy").

---

## The team · Gemini Tokyo 2026

Built in one day by Atul, Ayan, Padmanabhan, Shane, and Valerio.

![The Venn Team](presentation/versions_of_you.jpeg)
