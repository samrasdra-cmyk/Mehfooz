# Product Requirements Document

## PAKANGELS GENAI & AGENTIC AI TRAINING
### MID HACKATHON - COHORT 12

**Product:** Mehfooz

**Document purpose:** Define the problem, prototype scope, requirements, safety
constraints, and next steps for the Cohort 12 mid-hackathon project.

## 1. Product summary

Mehfooz is a web-based prototype exploring how satellite imagery, image
analysis, risk scoring, and multilingual notifications could support
Glacial Lake Outburst Flood (GLOF) monitoring in Northern Pakistan. The
prototype currently focuses on two registered demo regions: Shishper and
Passu.

The application demonstrates an end-to-end workflow: request an analysis,
inspect image-derived indicators and a risk score, review analysis history,
and prepare an alert if the configured critical threshold is crossed. External
integrations are optional. Without satellite credentials the application
generates synthetic imagery, and several analysis outputs use simple
heuristics.

Mehfooz is not an operational warning service. Its imagery, measurements,
thresholds, translations, recipients, and evacuation routes are not validated
for emergency decisions.

## 2. Problem and opportunity

Glacial lakes and surrounding terrain can change over time, while communities
downstream need understandable and timely information. Monitoring workflows
can involve multiple data sources and communication channels. This project
prototypes how those steps might be connected in a single reviewable system,
with localized alert formats as a design goal.

The hackathon prototype is intended to make the workflow tangible and to
identify what must be improved before a field-validated early-warning product
could be considered.

## 3. Product vision

Create an accessible, explainable monitoring and alerting workflow that helps
authorized teams review evidence about glacial-lake conditions and communicate
verified guidance in languages understood by affected communities.

The prototype supports exploration of that vision; it does not establish that
the current model or data can reliably detect hazards or issue warnings.

## 4. Users and stakeholders

These are intended user groups for product discovery, not confirmed customers
or deployment partners:

- **Monitoring analysts:** review imagery, measurements, and trends for
  selected regions.
- **Emergency-management teams:** review verified risk information and decide
  whether an official communication is appropriate.
- **Community-facing communicators:** prepare clear multilingual messages for
  approved distribution.
- **Project team and evaluators:** demonstrate the workflow, test assumptions,
  and prioritize improvements.

Any real deployment would require consultation with relevant authorities,
local communities, and subject-matter experts.

## 5. Goals

1. Demonstrate a complete region-to-analysis-to-alert workflow.
2. Show the data and factors that contribute to a risk estimate.
3. Keep the system testable without requiring paid service credentials.
4. Make alert language and audio part of the product design.
5. Clearly distinguish prototype outputs from verified emergency guidance.
6. Document limitations and a responsible path toward validation.

## 6. Non-goals

The current hackathon scope does not:

- Issue official public warnings or replace emergency-management authorities.
- Guarantee real-time, daily, or uninterrupted satellite-data availability.
- Provide validated flood forecasts, dam-breach predictions, or hydrological
  models.
- Claim that pixel heuristics or the current risk thresholds are scientifically
  calibrated.
- Guarantee delivery, correctness, or availability of translation, speech, or
  SMS providers.
- Provide verified evacuation routes, recipient consent management, or a
  production-ready mobile application.

## 7. Current prototype scope

### 7.1 Included capabilities

- A browser dashboard with a region selector, map layers, risk indicators,
  analysis history chart, and alert/speech controls.
- Two hard-coded demo regions: Shishper Glacial Lake and Passu Glacial Lake.
- A FastAPI service exposing region, status, analysis, history, and speech
  endpoints.
- Image retrieval through Sentinel Hub when credentials and the integration
  are available; synthetic image generation otherwise.
- Pixel-based water-area estimation and heuristic channel/snowmelt indicators.
- Optional Qwen-VL scene description. The numerical lake-area estimate remains
  pixel-based.
- Configurable risk weights and critical threshold.
- Translation and voice integrations with fallback behavior, plus Twilio SMS
  when configured.
- Persistent analysis records through SQLModel, using SQLite by default.
- Celery tasks and a Redis-backed daily schedule for analysis runs.

### 7.2 Current prototype limitations

- The synthetic image generator is for software demonstration, not
  environmental observation.
- RGB pixel thresholds are not a validated water-segmentation or lake-area
  method. Channel and snowmelt indicators are also heuristics.
- Risk weights and threshold defaults are placeholders and are not calibrated
  against historical GLOF events.
- Qwen-VL produces narrative scene descriptions; it is not the source of the
  numerical area estimate.
- Region coordinates, recipient numbers, and evacuation-route text are
  hard-coded demo data. They are not verified operational data.
- Translation and speech may use external providers and can fail, be
  rate-limited, or produce inaccurate language.
- Real satellite, model, translation, speech, SMS, scheduled-worker, and
  database deployments require provider configuration and end-to-end
  verification.

### 7.3 Alert system and Alert Agent

The Alert Agent is the pipeline capability that prepares a notification bundle
when the risk engine marks an analysis as critical. It is currently
orchestrated by `app/pipeline.py`, with translation, speech, SMS, and route
logic in their respective adapters and modules.

The current notification flow is:

1. Compare the computed risk score with the configured critical threshold. The
   current scorer marks a result critical only when its score is strictly
   greater than the threshold.
2. Construct an English warning containing the region name, risk score, and
   estimated lake area. Add a suggested route when the region has an entry in
   the hard-coded demo route table.
3. For each configured alert language (Urdu, Sindhi, and Pashto), translate
   the message and request voice output.
4. Send the translated message to each region recipient. When Twilio is not
   configured, the SMS adapter logs and returns a mock result instead of
   sending an SMS.
5. Return the per-language alert data with the analysis and store whether an
   alert bundle was generated in the analysis record.

The current flow does not verify translation quality, confirm that a recipient
received or understood a message, or wait for human approval before using
configured live integrations. Demo recipient numbers and route text are
placeholders. These constraints must be resolved through verified data,
human review, consent, delivery monitoring, and authority-approved escalation
procedures before any real-world use.

**Team contribution:** Hafiz Muhammad Salman - Alert Agent module and
PRD/documentation.

## 8. User journeys

### 8.1 Review a region

1. The user opens the dashboard.
2. The dashboard loads the available region registry.
3. The user selects a region and inspects its location and recent analysis
   history.

### 8.2 Run and review an analysis

1. The user chooses a region and analysis date.
2. The dashboard requests an on-demand analysis from the API.
3. The service obtains an image or generates a synthetic demo image according
   to configuration.
4. The pipeline computes indicators and a risk score, stores the result, and
   returns the analysis.
5. The dashboard displays the results and any generated alert information.

### 8.3 Review an alert

1. The pipeline checks the score against the configured critical threshold.
2. If the threshold is crossed, the pipeline prepares translated messages,
   speech output, and SMS results according to configured integrations.
3. The user treats the result as a prototype demonstration only; an authorized
   human must independently verify evidence and wording before any real-world
   communication.

## 9. Functional requirements

Status labels describe the current repository implementation: **Implemented**
means a code path exists, not that it has been validated for operational use.

| ID | Requirement | Current status |
| --- | --- | --- |
| FR-01 | The system shall expose a service status and registered region list. | Implemented |
| FR-02 | The system shall let a user view and select a configured region. | Implemented for the two demo regions |
| FR-03 | The system shall accept an on-demand analysis request for a known region and return a clear error for an unknown region. | Implemented |
| FR-04 | The pipeline shall retrieve configured imagery or provide synthetic imagery for a no-credential demo. | Implemented; live retrieval depends on configuration and provider availability |
| FR-05 | The pipeline shall return image-derived indicators, a risk score, and the inputs/components used by the scorer. | Implemented with prototype heuristics |
| FR-06 | The system shall store analysis records and expose recent history by region. | Implemented |
| FR-07 | The system shall prepare an alert only when the configured critical-risk condition is met. | Implemented |
| FR-08 | The alert workflow shall support configured translation, voice, and SMS integrations with non-live fallbacks where available. | Partially implemented; provider and language coverage varies |
| FR-09 | The dashboard shall display region, risk, image, history, and alert information from the API. | Implemented; provider and browser availability apply |
| FR-10 | The system shall support scheduled daily analysis through Celery and Redis. | Implemented in code; deployment and schedule require verification |
| FR-11 | The system shall label synthetic or heuristic results and prevent them from being mistaken for validated warnings. | Required product behavior; strengthen consistently across UI and API |
| FR-12 | Administrators shall manage verified recipients, consent, routes, and escalation policies. | Future requirement |

## 10. Risk scoring and data interpretation

The current scoring code computes an area score from the expansion factor,
assigns a binary channel score, maps low/medium/high snowmelt indicators to
numeric values, and combines the components with configurable weights. The
default weights are area `0.5`, channel `0.3`, and melt `0.2`; the default
critical threshold is `0.65`. The current critical comparison is strictly
greater than the threshold.

These values are implementation defaults, not scientifically justified
decision thresholds. Before field use, the team would need to define reliable
measurements, gather appropriately governed historical and current data,
evaluate false positives and false negatives, document uncertainty, and obtain
expert review.

Every user-facing risk display should identify its date, region, data source,
analysis method, score components, and prototype/validation status. A single
score must not be presented as a guarantee that a region is safe or unsafe.

## 11. Non-functional requirements

- **Safety:** communicate prototype status, uncertainty, and non-operational
  routes and scores where users encounter them.
- **Reliability:** surface provider failures and stale or missing data instead
  of implying a successful live analysis.
- **Explainability:** expose the image/data source and score components used
  for a result.
- **Accessibility:** support readable layouts, keyboard-accessible controls,
  clear status text, and language-aware text rendering.
- **Privacy:** minimize personal data; do not use placeholder phone numbers for
  real sends; require consent, access controls, retention rules, and audit
  records before production messaging.
- **Security:** store credentials outside source control, validate inputs,
  restrict deployment CORS and API access, and protect externally reachable
  endpoints.
- **Maintainability:** keep analysis, scoring, integrations, persistence, and
  presentation separable and covered by focused tests.

## 12. Interfaces and integrations

### API surface

| Method and path | Purpose |
| --- | --- |
| `GET /status` | Service status and known region IDs |
| `GET /regions` | Region metadata |
| `POST /trigger-analysis/{region_id}` | Run analysis; accepts optional `run_date` |
| `GET /history/{region_id}` | Return recent records; optional `limit` |
| `POST /speech` | Generate short speech audio for supported language codes |
| `GET /docs` | Interactive API documentation |

### Optional external services

- Sentinel Hub for satellite imagery.
- Qwen-VL for optional scene descriptions.
- Google Cloud or LibreTranslate for translation.
- Google Cloud, Indic Parler-TTS, Edge TTS, or gTTS for speech, depending on
  language and configuration.
- Twilio for SMS.
- Redis for Celery task brokering and scheduled processing.

Each integration must remain optional for a basic local demo and must be
explicitly configured before it is treated as live.

## 13. Acceptance criteria for the hackathon prototype

1. A developer can install the base requirements and start the API/dashboard
   locally.
2. Automated tests cover the risk engine's baseline, critical, default-history,
   and capped-score behavior, plus a mocked end-to-end pipeline run.
3. The dashboard can request an analysis for each registered demo region and
   display the result and history returned by the API.
4. An unconfigured local run does not send real SMS messages.
5. The documentation and demo state clearly that synthetic inputs,
   heuristic metrics, routes, and scores are not operational safety guidance.
6. Optional provider behavior is described without claiming that every
   external service is always available.

## 14. Success measures

For the hackathon demonstration, success means:

- The documented local startup and test commands work in a clean environment.
- The end-to-end demo can show region selection, analysis, history, and the
  alert path without requiring real SMS credentials.
- A reviewer can identify which inputs are synthetic, which calculations are
  heuristic, and what is not validated.
- Team members can explain the current pipeline, limitations, and next
  validation steps.

Operational performance targets such as detection accuracy, alert lead time,
false-alarm rate, and delivery latency must be defined with domain experts and
measured on suitable data before any real deployment.

## 15. Roadmap

### Prototype hardening

- Make synthetic/demo versus live input status unmistakable in the dashboard
  and API responses.
- Expand focused tests for provider failures, threshold boundaries, and alert
  behavior.
- Validate the end-to-end setup and scheduled task configuration.

### Evidence and validation

- Replace blue-pixel estimates with an appropriate geospatial water-detection
  approach using validated inputs and documented spatial resolution.
- Compare estimates against authoritative labels and historical events.
- Calibrate and evaluate thresholds with qualified hydrology and disaster-risk
  experts; report uncertainty and error rates.

### Responsible field readiness

- Replace hard-coded region, route, and recipient data with verified,
  maintained sources and access controls.
- Establish local-language review, community consultation, consent, privacy,
  retention, and audit processes.
- Define human review, escalation, delivery confirmation, and fallback
  procedures with relevant authorities.
- Complete security, reliability, accessibility, and deployment reviews.

## 16. Assumptions and open questions

- Which authoritative satellite and ground-truth datasets can be used, and
  what permissions govern their use?
- Which experts and local stakeholders will review the analysis methodology,
  language quality, and route information?
- What evidence should be required before a human reviewer can approve an
  alert?
- Which languages, dialects, scripts, and accessibility requirements should
  the initial field workflow support?
- What privacy, consent, retention, and authorization requirements apply to
  contact and location data?
- How should the system behave when imagery is stale, obscured, unavailable,
  or contradictory?
- What service-level and maintenance responsibilities would be needed for
  operational use?

## 17. Team Members & Roles

- **Samra Safdar:** Team Lead - Core Vision/Risk pipeline, GitHub management,
  final submission.
- **Hafiz Muhammad Salman:** Alert Agent module and PRD/documentation.
- **Zoha Kashif:** RAG safety guidelines and Slides/Pitch Deck.
- **Ihrar Khan:** Sample metrics data, QA/testing notes, and Demo video
  walkthrough.

## 18. Change management

This PRD describes the Cohort 12 mid-hackathon scope. Update it when product
scope or validated behavior changes. Keep implemented prototype behavior
separate from proposed requirements, and record evidence before describing a
capability as operational or validated.
