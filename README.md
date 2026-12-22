<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/853e09f7b20396080fbace644822a79ba9302100/assets/motion-hd/lumenia-mobile.gif">
  <img src="https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/853e09f7b20396080fbace644822a79ba9302100/assets/motion-hd/lumenia.gif" alt="Lumenia · Two interlocking loops representing turns in a conversation" width="100%">
</picture>

<sub>[DXT Research](https://github.com/ablanchard-dev) &nbsp; / &nbsp; FastAPI · SQLite &nbsp; · &nbsp; [3D animation](https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/853e09f7b20396080fbace644822a79ba9302100/assets/motion-hd/lumenia.gif) &nbsp; · &nbsp; [Still image](https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/cd426122b922af6f1e0abc06374e0a621677ce43/assets/titanium/lumenia.jpg)</sub>

[Run](#run) &nbsp; · &nbsp; [Tests](#tests) &nbsp; · &nbsp; [Disclaimer](#disclaimer)

[![CI](https://github.com/ablanchard-dev/lumenia/actions/workflows/ci.yml/badge.svg)](https://github.com/ablanchard-dev/lumenia/actions/workflows/ci.yml)

Lumenia helps neurodivergent people start a task, put a recurring thought into words or prepare for a difficult conversation. A FastAPI server delivers the chat interface and routes requests to an available language model provider.

Full-stack: FastAPI + SQLite + a served SPA, a multi-provider LLM chain with failover,
a **server-enforced** access gate, and a blocking crisis-safety check — packaged with
Docker, tested in CI.

This repository is code to run yourself, **not a hosted service**: there is no public
instance to sign up to, and whoever runs an instance can read what is stored in it.
Lumenia is **not a medical device** and does not replace a health professional. In
distress in France: **3114** (suicide prevention, free, 24/7) or 15 (medical emergencies).

![Lumenia home screen](docs/lumenia.png)

![Lumenia consent screen: data, medical and crisis-line disclosures](docs/lumenia-consent.png)

<details>
<summary><strong>A conversation from the first screen</strong> · Diagram and example</summary>

```mermaid
flowchart TD
A[Consent] --> B[Entry questions]
B --> C{Server grants access?}
C -->|Yes| D[Chat]
C -->|No| E[Gated response]
D --> F[Provider routing]
classDef core fill:#191920,stroke:#FF509E,color:#FFF7FB
class C core
```

Try a concrete request such as “Help me split cleaning my desk into three steps.” The [data notes](#how-it-works) explain which records stay in the browser, which are stored in SQLite and what the model provider receives.

**Suggested next check**  
Test the same request before and after the entry gate clears. Check the API response as well as the visible screen.

</details>

## Run

Requirements: Python 3.11 — the version both images ship (`FROM python:3.11-slim`) and the one CI validates. At least one free API key is recommended (links are in
`backend/.env.example`); without a key, the app still works in a degraded mode.

```
cd backend
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
copy .env.example .env        # paste one or more keys into it
.venv\Scripts\python -m uvicorn app.main:app --port 8000
```

Then http://127.0.0.1:8000

On Windows, `setup_windows_backend.ps1` chains these steps. Docker:
`docker compose up --build`.

**Behind a reverse proxy** (Render, Fly, nginx...), set `LUMENIA_DERRIERE_PROXY=1`.
The rate limiter then reads `x-forwarded-for` to tell visitors apart; without a proxy
every request arrives with the host's own address, so one noisy visitor would lock
everyone else out. Left unset, the header is ignored on purpose: it is written by the
client, and trusting it would let a ten-line loop reset its LLM quota at will.

## How it works

- **Entry.** Consent, then a short run of cognitive challenges across six WAIS-inspired
  dimensions (verbal comprehension, fluid reasoning, working memory, visuospatial
  reasoning, processing speed, free expression), mostly multiple-choice with a few open
  answers. It initializes a cognitive profile reused afterwards to adapt the chat's
  answers, and the SPA only reveals the chat once the run clears the pass threshold.
  The gate is **enforced server-side** (`ENTRY_PASS_RATIO = 0.85`): `/chat` returns a
  gated response until the entry result is recorded as passed, so calling the API
  directly does not bypass it. The 3114 crisis line stays reachable at every step —
  including in the gated response.
- **Local data.** Conversations stay in the browser (localStorage), and message
  content is only sent to the LLM provider for the duration of a response. Four things do
  persist server-side in the local SQLite, unencrypted: the entry-test answers (cognitive
  profile), a risk flag set by the crisis check, journal entries (`/journal`), and the
  display preferences (low-stimulation mode, font size, pacing). This line said "three"
  and left the preferences out until 18/09/2026 — they are not a light/dark theme,
  `low_stim` says something about the person. `/confidentialite` lists the four tables,
  and a test now holds both that page **and** this line to what `app/models.py` declares.
- **Safety.** Built-in distress detection on every free-text input (chat, the helper
  tools and the journal): if a message hints at suicidal thoughts, Lumenia stops short and
  points to 3114, without calling the model.
- **Per browser.** The entry gate, the risk flag, the profile and the journal are kept per
  visitor: each browser draws a random identifier (`X-Lumenia-Id`) and only reads what it
  wrote. There are no accounts: clearing the browser's storage loses access to that data,
  and whoever runs the instance can still read all of it.
- **LLM.** A chain of free providers (Gemini, Cerebras, Groq, Mistral) with automatic
  failover when a quota runs out. They all speak the OpenAI protocol; a provider with
  no key is simply skipped.

Server persistence is a local SQLite (`backend/data/lumenia.db`). The current UI
lives in `backend/static/` and is served by the backend.

The `frontend/` folder is the older Streamlit interface. It is **superseded, but
still wired**: `docker compose up` builds and runs it, and `run_frontend.bat` and
`setup_windows_frontend.ps1` still launch it from the repo root. Until 18/09/2026
this section claimed the opposite, and that claim is why nobody opened that
interface for a long time — long enough for it to show the 3114 crisis line only
under a condition. Whether to keep both interfaces or drop the compose service is
still open. A test now keeps this section and `docker-compose.yml` in agreement,
in both directions.

## Entry question bank

The entry questions live in `backend/app/entry_bank.json` — about 300 original items
across six dimensions, mostly multiple-choice plus some open answers (original items
only: real psychometric tests are copyrighted and clinically reserved). The
`backend/_verify_bank.py` script independently recomputes every computable answer
(sequences, arithmetic, days, logic) and checks the multiple-choice items structurally
(the key points to a real, non-empty, distinct choice):

```
cd backend
.venv\Scripts\python _verify_bank.py
```

## Tests

```
cd backend
.venv\Scripts\pip install pytest
.venv\Scripts\python -m pytest
```

350+ parametrized cases (`backend/tests/`), run in CI on every push, from **422 test
functions**. The number of cases pytest reports is larger and grows with the suite; the
function count is the one written here, because it can be counted without running anything —
and a test holds it **exactly**, so adding a test turns this line red until it is updated.
The floor read "70+" until 18/09/2026, back when it was true; nothing was false about it
afterwards either, since the real figure is far more than 70, and that is exactly why it sat
there while the suite grew fivefold. The same day, the two exact numbers that replaced it
("378 passing, from 226 test functions") were already stale when written — hence a guard on
the one that can be derived rather than remembered. They cover crisis detection, the
server-side access gate (entry threshold enforced on `/chat`, with the 3114 line still
reachable when gated), the unavailable-judge flag on the entry parcours, and the clinical
scores. The clinical scores are legacy
assessment endpoints (PHQ-9/GAD-7), not used by the current UI. Crisis detection is
blocking: any change to `backend/app/chat.py` must keep it green.

## Disclaimer

Lumenia is not a medical device and does not replace a health professional. In
distress: 3114 (France's national suicide-prevention line, free, 24/7) or 15 (medical
emergencies).

---

<a href="https://github.com/ablanchard-dev"><img width="100%" src="https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/edb1c33353f4785d3991c06272c768fb8bdbb7b2/assets/motion-hd/signature.gif" alt="DXT Research · Alexandre Blanchard"></a>

[Profile](https://github.com/ablanchard-dev) &nbsp; / &nbsp; [ClaimCheck](https://github.com/ablanchard-dev/claimcheck#readme) &nbsp; · &nbsp; [Warzone AI Montage](https://github.com/ablanchard-dev/warzone-ai-montage#readme) &nbsp; / &nbsp; [All repositories](https://github.com/ablanchard-dev?tab=repositories)
