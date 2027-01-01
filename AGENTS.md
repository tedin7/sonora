# AGENTS.md — `sonora`

Guidelines for AI coding agents working in `tedin7/sonora`.

## Mission & Invariants

- Pure-Blood sans-I/O protocol core, explicit 10-state Hibernate/Resume session state machine, and exact integer micro-USD budget guardrail for Google Gemini Live API (`Blood 0.0.28`, MIT).
- Keep `caps: []`, zero host I/O, zero `unsafe`, zero FFI. Transport adapters (`pkg/http` + `pkg/tls/awslc`) live at the host boundary.
- Keep `BudgetMeter` in exact integer `u64` micro-USD (`MICRO_PER_USD = 1_000_000`) — never convert to floating point.
- Keep `SessionState` and `Action` explicit tagged unions — never add coupled booleans.

## Repository Map

- `state.blood` — `LiveModel`, `Voice`, `SessionState`, `Action`, `SessionMachine`
- `wire.blood` — `BidiGenerateContent` encoders, `decode_server_frame`, `decode_server_events`, JSON helpers
- `budget.blood` — `BudgetStatus`, `BudgetMeter`, exact micro-USD rates and `$75`/`$95` defaults
- `sonora_tests.blood` — deterministic state, wire, and budget unit tests
- `skills/sonora/SKILL.md` — agent skill reference

## Verification

```sh
blood map --sig
blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Contributing Rules

- Add golden fixture tests in `sonora_tests.blood` for every new wire event or state transition.
- Never embed API keys in fixtures, tests, or documentation.
