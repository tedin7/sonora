<p align="center">
  <a href="https://tedin7.github.io/sonora/">
    <img src="site/headline.png" alt="sonora — Pure-Blood Gemini Live Sans-I/O Protocol Core" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/sonora/">Live Site</a> ·
  <a href="skills/sonora/SKILL.md">Agent Skill</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/sonora/actions/workflows/ci.yml"><img src="https://github.com/tedin7/sonora/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/sonora/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="sonora live demo preview">
    </picture>
  </a>
</p>

Pure-Blood sans-I/O protocol core, explicit Hibernate/Resume session state machine, and exact integer micro-USD budget guardrail for the **Google Gemini Live API** (`models/gemini-4-live`, `models/gemini-3.8-live`, `models/gemini-live-1`, `models/gemini-live-duplex-1`).

> **Independent project notice:** This is an independent project, not part of Blood (`anomalyco/blood`). Built and tested with AI assistance.

## Install

```sh
blood pkg add github:tedin7/sonora --name sonora
```

## You need | You write

| You need | You write |
| --- | --- |
| Create session FSM (45s idle sleep) | `let sm = sonora.SessionMachine.new(45_000)` |
| Encode Bidi `setup` with resumption | `let json = sonora.encode_setup(cfg)` |
| Tick clock & check hibernate effect | `let act = sm.on_tick(delta_ms)` |
| Track exact `u64` micro-USD duplex spend | `let status = meter.record_duplex_session(seconds)` |

## Agent Skill

```sh
npx skills add tedin7/sonora
```

See [`skills/sonora/SKILL.md`](skills/sonora/SKILL.md) and [`AGENTS.md`](AGENTS.md).

## Capabilities & Grants

- Core package `sonora` declares `caps: []` (zero host I/O, zero `unsafe`, zero FFI) so every state transition, wire frame, and budget limit is deterministically testable without network access.
- Transport adapters (`pkg/http` + `pkg/tls/awslc` in Blood `v0.0.28+`) live at the host boundary.

## What It Does

- **`SessionMachine`:** explicit session lifecycle (`Standby`, `Waking`, `Listening`, `Thinking`, `ExecutingTool`, `Speaking`, `AwaitingTask`, `HibernatedWait`, `ProactiveAlert`, `Consolidating`). Automatically hibernates the live audio stream after `idle_sleep_ms` (e.g. 45s) while waiting on long-running external tasks, saving the `sessionResumption` handle at `$0` cost and seamlessly resuming when the task finishes.
- **Wire codec (`BidiGenerateContent`):** encodes `setup` (voice selection, system instructions, `contextWindowCompression` for >15 min sessions, `sessionResumption`, function declarations), `realtimeInput` PCM 16 kHz audio chunks, `clientContent` proactive injections, and `toolResponse` frames; decodes server events.
- **`BudgetMeter`:** exact micro-USD accounting (`u64`) for token-based Live models and per-second Duplex sessions, with configurable warning (`$75`) and hard-stop (`$95`) limits.

## Help build it

Paste this into your coding agent (or try the budget estimator and live issues on the [live site](https://tedin7.github.io/sonora/#issues)):

```text
Clone https://github.com/tedin7/sonora, read AGENTS.md, JOIN.md, and docs/ROADMAP.md, pick an open issue, keep caps: [] with zero unsafe/FFI, run blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test, and open a PR.
```

## Limits

- Core `sonora` is sans-I/O; WebSocket/TLS transport is wired by the host application.
- `decode_server_frame` currently handles the core `BidiGenerateContent` JSON event set; Live Interactions API (`gemini-live-1` / `gemini-live-duplex-1`) wire framing will be added alongside the live transport adapter.

## Development

```sh
blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
```

## License

MIT
