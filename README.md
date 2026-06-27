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
cd adk && ../. venv/bin/python main.py       # runs on :8080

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

## 💡 Key design decisions

- **Sequential debate, not parallel**: each voice sees the running transcript so it
  builds on and reacts to prior points, producing a fluid discussion rather than
  isolated opinions.
- **De Bono thinking hats per round**: openings use the White hat (facts), the
  clash uses the Black hat (critique). The hats are in `counselors/hats/` and can
  be swapped or extended.
- **One contract, two runtimes**: the orchestrator runs as the Cloud Run ADK
  backend *and* deploys unchanged to Vertex Agent Engine, satisfying both judging
  requirements.
- **`thinking_budget=0` on spoken lines**: keeps persona lines fast (~1s each)
  without sacrificing quality; the moderator uses a larger budget.
- **Demo-safety cache**: `adk/agent_council/demo_cache.json` holds a known-good
  debate; set `COUNCIL_FORCE_CACHE=1` to replay it instantly on stage.

---

## The team · Gemini Tokyo 2026

Built in one day by Atul, Ayan, Shane, and Valerio.
