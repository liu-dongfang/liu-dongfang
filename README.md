# Dongfang Liu

M.S. student at Nanjing Medical University working on controlled LLM workflow prototypes: deterministic orchestration, schema-first agent I/O, event logging, transcript replay, and risk-aware action boundaries.

## Start Here

### 1. [scid-agent-showcase](https://github.com/liu-dongfang/scid-agent-showcase)

Public engineering subset of a structured interviewing research prototype.

- Deterministic flow control for phase, module, and transition logic
- Schema-backed evidence collection and structured output contracts
- Event logging, transcript replay, and compact report reconstruction
- Risk-aware interruption path for safer workflow control

Review first: `server/orchestrator/flow_controller.py`, `packages/schemas/`, `server/orchestrator/event_bus.py`, `server/services/transcript_importer.py`, `server/services/report_service.py`, `tests/`.

Boundary: public showcase only; synthetic/safe-to-share assets; not a clinical diagnostic tool or medical device.

### 2. [clinical-interview-voice-agent](https://github.com/liu-dongfang/clinical-interview-voice-agent)

Voice-agent prototype for structured interviewing.

- VAD-based interruption handling
- Modular ASR / LLM / TTS / playback backends
- Streaming dialogue-state wrapper
- Lightweight scripted assessment example

Role in portfolio: shows interaction-layer and voice-orchestration work, not a clinical product claim.

### 3. [flight-deal-finder-showcase](https://github.com/liu-dongfang/flight-deal-finder-showcase)

Side product prototype for flight-deal discovery and decision support.

- Curated discovery
- True-cost breakdowns
- Route tracking
- Editorial UX for comparison and scanning

Role in portfolio: side evidence for frontend/product judgment, prototype delivery, and polished demo completion.

## Current Focus

- LLM workflow orchestration
- Replayable session review and agent observability
- Schema-first agent I/O
- Risk-aware action boundaries
- Inspectable AI application prototypes

## Claim Boundaries

- I use `specialized LLM roles` when describing Interviewer / Extractor / Evaluator / RiskMonitor-style components.
- I avoid presenting this work as a general autonomous multi-agent system.
- Public repositories use synthetic or safe-to-share examples.
- Research prototypes are not clinical diagnostic tools, medical devices, or deployment claims.
