# Roadmap — `sonora`

> Pure-Blood sans-I/O protocol core, explicit Hibernate/Resume session state machine, and exact integer micro-USD budget guardrail for the Google Gemini Live API.

## What It Does Today

- Zero-I/O (`caps: []`) `SessionMachine` with automatic hibernation after `idle_sleep_ms` while preserving `sessionResumption` handles at $0 idle cost.
- Core `BidiGenerateContent` wire codec covering `setup` (voice, system instructions, `contextWindowCompression`, `sessionResumption`, function declarations), PCM 16 kHz `realtimeInput`, `clientContent`, and `toolResponse`.
- Exact `u64` micro-USD `BudgetMeter` supporting both token-priced Live models (`gemini-4-live`, `gemini-3.8-live`) and per-second Duplex models (`gemini-live-1`, `gemini-live-duplex-1`).

**Capabilities & safety:** caps: [] (zero host I/O, zero unsafe, zero FFI, no grants required)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `state.blood` | Explicit `SessionMachine` lifecycle (`Standby`, `Waking`, `Listening`, `Thinking`, `ExecutingTool`, `Speaking`, `AwaitingTask`, `HibernatedWait`, `ProactiveAlert`, `Consolidating`) with idle-sleep hibernation and `sessionResumption` handle preservation. |
| `wire.blood` | `BidiGenerateContent` JSON codec for `setup`, `realtimeInput` PCM 16 kHz audio chunks, `clientContent` proactive injections, `toolResponse` frames, and server event decoding. |
| `budget.blood` | Exact integer micro-USD (`u64`) `BudgetMeter` for token-based Live models and per-second Duplex sessions with warning and hard-stop limits. |
| `sonora_tests.blood` | Deterministic unit tests covering state transitions, wire encoding/decoding, and budget enforcement. |

## How We're Expanding It

### Live Interactions API Wire Framing

- Extend `wire.blood` to encode/decode the Live Interactions API framing for `gemini-live-1` and `gemini-live-duplex-1` alongside `BidiGenerateContent`.
- Add complete server event variants (`goAway`, `sessionResumptionUpdate`, `usageMetadata`, tool cancellation) with round-trip fixtures.

### Host Transport Adapter & Reconnect Policy

- Publish a separate optional adapter or example wiring `sonora` to `pkg/http` + `pkg/tls/awslc` while keeping core `sonora` at `caps: []`.
- Add deterministic exponential backoff and resume-token expiration helpers in `state.blood`.

### Cost Model & Guardrail Hardening

- Add golden test vectors for long >15-minute compressed sessions and multi-turn tool call billing.
- Document per-model pricing table update helpers and emit structured warning snapshots before hard stops.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/sonora/issues) or start a thread in [Discussions](https://github.com/tedin7/sonora/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
