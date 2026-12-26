<img width="1920" height="911" alt="Screenshot (90)" src="https://github.com/user-attachments/assets/c89e8629-50af-49e7-b992-ff182e531769" />

# Mehfooz

## PAKANGELS GENAI & AGENTIC AI TRAINING
### MID HACKATHON - COHORT 12

Mehfooz is a flood and Glacial Lake Outburst Flood (GLOF) monitoring prototype
focused on glacial lake regions in Northern Pakistan. It brings together
satellite-image ingestion, heuristic risk scoring, a monitoring dashboard, and
multilingual alert generation to help teams explore how an early-warning
workflow could work.

> **Prototype notice:** Mehfooz is a hackathon-stage decision-support
> prototype. Its current image analysis, risk scores, routes, and example
> recipients are not validated for emergency response. Do not use dashboard
> output as an official warning or evacuation instruction.

## Project overview

Glacial lake conditions can change and downstream communities may have limited
time to respond. Mehfooz demonstrates a workflow for selecting a monitored
region, analyzing an image, reviewing a risk estimate, and preparing alerts in
local languages.
<img width="1890" height="948" alt="Screenshot (85)" src="https://github.com/user-attachments/assets/2cd2e00b-446b-42b4-9fbd-7670863db176" />

The current application includes:

- A web dashboard for the Shishper and Passu lake demo regions, with map and
  historical analysis views.
- A FastAPI backend that serves region data, triggers an analysis, returns
  recent records, and generates speech audio.
- A pipeline that obtains a Sentinel-2 image when configured, otherwise creates
  synthetic demo imagery; estimates lake metrics with pixel heuristics; scores
  risk; and records results.
- Optional alert integrations for translation, text-to-speech, and SMS, with
  fallback behavior when services are unavailable or unconfigured.
- A Celery task and beat schedule for daily analysis runs using Redis.

For detailed goals, requirements, constraints, and future work, see the
[Product Requirements Document](docs/PRD.md).

## How it works

1. Select a registered lake region and request an analysis from the dashboard
   or API.
2. The backend gets a satellite image if Sentinel Hub is configured; otherwise
   it creates a synthetic image for the demo.
3. Pixel-based heuristics estimate water area, possible channels, and a
   snowmelt indicator. Qwen-VL can optionally provide a scene description; it
   does not provide the numerical area measurement.
4. The risk engine combines area expansion, channel, and snowmelt scores using
   configurable weights and a critical threshold.
5. If the score crosses the threshold, the pipeline prepares multilingual
   alerts, voice output, and SMS results according to configured integrations.
6. Analysis results are stored in SQLite by default, or in the configured
   database, and can be retrieved for the dashboard history.

The current scoring and image-analysis methods are prototypes and require
validation against authoritative imagery and historical events before any
operational use.
<img width="1877" height="921" alt="Screenshot (87)" src="https://github.com/user-attachments/assets/d69a4a09-d5f4-4f0b-a798-3ea730535a72" />
## Alert system and Alert Agent

The Alert Agent is the pipeline stage that turns a critical analysis into
prepared notifications. It is coordinated by `app/pipeline.py` and uses the
translation, voice, SMS, and demo-route adapters:

1. The pipeline checks whether the risk score is above the configured critical
   threshold. No alert bundle is generated if it is not.
2. For a critical result, it creates an English warning with the region, score,
   and estimated lake area, and adds a route from the local demo route table
   when one is available.
3. It prepares Urdu, Sindhi, and Pashto messages, requests voice output, and
   sends each message to the region's configured recipients.
4. With Twilio configured, SMS is sent through Twilio; otherwise, SMS is
   recorded as a mock result. Translation and speech use configured providers
   and their available fallbacks.
5. The analysis record stores whether alerts were generated, and the API
   response includes the per-language alert results.

**Team contribution:** Hafiz Muhammad Salman - Alert Agent module and
PRD/documentation.

This is a prototype notification flow, not an approved emergency alert
service. Demo recipients and route text are placeholders, translations and
audio may be inaccurate or unavailable, and a generated or logged message
does not establish that a recipient received or understood it. Keep live SMS
credentials unset for demos.

## Technology

| Area | Current implementation |
| --- | --- |
| API and application | Python, FastAPI, Uvicorn |
| Dashboard | HTML, CSS, JavaScript, Leaflet, Chart.js |
| Image processing | Pillow, NumPy; optional Qwen-VL integration |
| Satellite imagery | Optional Sentinel Hub integration; synthetic images for demo |
| Risk history | SQLModel with SQLite by default; PostgreSQL is configurable |
| Scheduled analysis | Celery with Redis |
| Translation and speech | Optional Google Cloud and LibreTranslate; Edge TTS, gTTS, and Indic Parler-TTS paths |
| SMS | Optional Twilio integration; mock logging when not configured |


## Quick Start (run locally)

No API keys are needed for a first run: without external credentials, the app uses its mock/demo fallbacks (for example, synthetic demo imagery and mock SMS; see [Configuration](#configuration-and-integrations)). The frontend is static and is served by FastAPI, so there is no npm install or frontend build step. Requirements: Python 3.11 (as used by the Docker image) and pip.

```bash
git clone https://github.com/samrasdra-cmyk/Mehfooz.git
cd Mehfooz
python -m venv .venv
```

Activate the virtual environment:

```bash
# macOS/Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install dependencies and start the API and dashboard:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Open [http://localhost:8000](http://localhost:8000) for the dashboard or
[http://localhost:8000/docs](http://localhost:8000/docs) for the interactive
API documentation.

<img width="1920" height="960" alt="Screenshot (88)" src="https://github.com/user-attachments/assets/edc75a79-0c4f-4e36-a820-5647cb6c64be" />
To run the tests:

```bash
python -m pytest
```

## Configuration and integrations

The application can run without external credentials. Copy `.env.example` to
`.env` to configure optional integrations. Never commit real credentials.
![Uploading Screenshot (89).png…]()

| Setting or credential | Purpose |
| --- | --- |
| `SH_CLIENT_ID`, `SH_CLIENT_SECRET` | Enable Sentinel Hub image retrieval |
| `QWEN_ENABLED`, `QWEN_MODEL_NAME` | Optionally enable Qwen-VL scene descriptions; the full model dependencies are in `requirements-full.txt` |
| `GOOGLE_APPLICATION_CREDENTIALS` | Enable Google Cloud translation and text-to-speech |
| `LIBRETRANSLATE_URL`, `LIBRETRANSLATE_ENABLED`, `LIBRETRANSLATE_API_KEY` | Configure LibreTranslate |
| `TTS_ENGINE` | Select `auto`, `edge`, `gtts`, or `mock` for supported voice paths |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER` | Enable real SMS sending |
| `DATABASE_URL` | Select the database; defaults to local SQLite |
| `REDIS_URL` | Configure Redis for Celery |
| `RISK_CRITICAL_THRESHOLD`, `RISK_WEIGHT_AREA`, `RISK_WEIGHT_CHANNEL`, `RISK_WEIGHT_MELT` | Adjust prototype risk parameters |

An analysis may call configured external services. For safe demos, leave SMS
credentials unset and make clear when outputs are synthetic or heuristic.
Some translation and speech providers require network access, and provider
availability is not guaranteed.

## API endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /status` | Service status and registered region IDs |
| `GET /regions` | Region metadata |
| `POST /trigger-analysis/{region_id}` | Run an on-demand analysis; optional `run_date` query parameter |
| `GET /history/{region_id}?limit=20` | Return recent stored analyses for a region |
| `POST /speech` | Generate short English, Urdu, Sindhi, or Pashto audio |
| `GET /docs` | Interactive OpenAPI documentation |

## Repository layout

```text
app/                 FastAPI API, analysis pipeline, integrations, and data models
frontend/            Browser dashboard
data/                Runtime-generated images and media
notebooks/            Exploratory analysis
tests/                Pipeline and risk-engine tests
docs/PRD.md           Product requirements and project scope
requirements.txt      Base runtime and test dependencies
requirements-full.txt Optional, heavier real-model integrations
```

## Team Members & Roles

- **Samra Safdar:** Team Lead - Core Vision/Risk pipeline, GitHub management,
  final submission.
- **Hafiz Muhammad Salman:** Alert Agent module and PRD/documentation.
- **Zoha Kashif:** RAG safety guidelines and Slides/Pitch Deck.
- **Muhammad Ihrar:** Sample metrics data, QA/testing notes, and Demo video
  walkthrough.

Built with ❤️ for Pakistan's future.
