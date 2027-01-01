---
name: sonora
description: Use when building sans-I/O Gemini Live API voice assistants, Hibernate/Resume session state machines, BidiGenerateContent JSON wire codecs, or exact micro-USD budget guardrails in pure Blood with tedin7/sonora.
---

# sonora (Pure-Blood Gemini Live Sans-I/O Core)

Pure-Blood sans-I/O protocol core, explicit 10-state Hibernate/Resume session state machine, and exact integer micro-USD budget guardrail for Google Gemini Live API (`models/gemini-4-live`, `models/gemini-3.8-live`, `models/gemini-live-1`, `models/gemini-live-duplex-1`). `v0.1.0`, Blood `0.0.28`, MIT, `caps: []`.

## Install

```sh
blood pkg add github:tedin7/sonora --name sonora
```

## Capabilities

- `caps: []` — zero host I/O, zero `unsafe`, zero FFI. Transport adapters (`pkg/http` + `pkg/tls/awslc`) live at the host boundary.

## Quick API

```blood
let sm = sonora.SessionMachine.new(45_000) // hibernate after 45s idle wait
let act = sm.on_wake()                     // Action.OpenLive { resumption_handle }
sm.on_setup_complete()
sm.on_resumption_handle("h_abc")
let tick_act = sm.on_tick(50_000)          // Action.HibernateLive { chat_id, resumption_handle }

let meter = sonora.BudgetMeter.default_ultra() // $75 warn / $95 hard stop
let status = meter.record_duplex_session(60)   // 1,500 micro-USD/s (min 15s)
```

Wire codec (`wire.blood`): `encode_setup`, `encode_interactions_setup`, `encode_audio_chunk`, `encode_audio_stream_end`, `encode_client_text`, `encode_tool_response`, `encode_flash_consolidation_request`, `decode_server_frame`, `decode_server_events`, `decode_flash_text`.

## Pricing Rates in `budget.blood`

- `MICRO_PER_USD = 1_000_000` (exact `u64`, zero floating-point drift)
- Live token rates: input audio `$3.00/1M`, output audio `$12.00/1M`, cached audio `$0.15/1M`
- Duplex per-second rate: `$0.09/min` = `1_500 micro-USD/sec` (minimum 15s billed)
- Default guardrails (`default_ultra()`): warn `$75`, hard limit `$95`

## Common Pitfalls

- Do not add network/TLS/WebSocket I/O to core `sonora` — keep it `caps: []` and return `Action` effects to the host.
- Do not switch `BudgetMeter` to `f64`.
- `decode_server_frame` covers the core `BidiGenerateContent` subset; `goAway` / `usageMetadata` / `toolCallCancellation` and Live Interactions framing are open issues.

## Inspect & Verify

```sh
blood map --sig
blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
```
