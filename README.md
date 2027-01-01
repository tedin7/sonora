# sonora

[![CI](https://github.com/tedin7/sonora/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/sonora/actions/workflows/ci.yml) &nbsp; [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood sans-I/O protocol core, explicit Hibernate/Resume session state machine, and exact integer micro-USD budget guardrail for the **Google Gemini Live API** (`models/gemini-4-live`, `models/gemini-3.8-live`, `models/gemini-live-1`, `models/gemini-live-duplex-1`).

> **Independent project notice:** This is an independent project, not part of Blood (`anomalyco/blood`). Built and tested with AI assistance.

## Capabilities & Grants

- Core package `sonora` declares `caps: []` (zero host I/O, zero `unsafe`, zero FFI) so every state transition, wire frame, and budget limit is deterministically testable without network access.
- Transport adapters (`pkg/http` + `pkg/tls/awslc` in Blood `v0.0.28+`) live at the host boundary.

## What It Does

- **`SessionMachine`:** explicit session lifecycle (`Standby`, `Waking`, `Listening`, `Thinking`, `ExecutingTool`, `Speaking`, `AwaitingTask`, `HibernatedWait`, `ProactiveAlert`, `Consolidating`). Automatically hibernates the live audio stream after `idle_sleep_ms` (e.g. 45s) while waiting on long-running external tasks, saving the `sessionResumption` handle at `$0` cost and seamlessly resuming when the task finishes.
- **Wire codec (`BidiGenerateContent`):** encodes `setup` (voice selection, system instructions, `contextWindowCompression` for >15 min sessions, `sessionResumption`, function declarations), `realtimeInput` PCM 16 kHz audio chunks, `clientContent` proactive injections, and `toolResponse` frames; decodes server events.
- **`BudgetMeter`:** exact micro-USD accounting (`u64`) for token-based Live models and per-second Duplex sessions, with configurable warning and hard-stop limits.

## Limits

- Core `sonora` is sans-I/O; WebSocket/TLS transport is wired by the host application.
- `decode_server_frame` currently handles the core `BidiGenerateContent` JSON event set; Live Interactions API (`gemini-live-1` / `gemini-live-duplex-1`) wire framing will be added alongside the live transport adapter.

## License

MIT
