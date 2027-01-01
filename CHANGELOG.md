# Changelog

## Unreleased

- Added interactive GitHub Pages broadcast console site (`index.html`, `site/`), agent skill (`skills/sonora/SKILL.md`), `AGENTS.md`, and `SECURITY.md`.

## v0.1.0

- Initial pure-Blood sans-I/O release (`caps: []`, zero `unsafe`, zero FFI, Blood `0.0.28`).
- Explicit 10-state `SessionMachine` with automatic idle-sleep hibernation and `sessionResumption` handle preservation.
- Core `BidiGenerateContent` wire codec (`setup`, `realtimeInput`, `clientContent`, `toolResponse`, server frame decoding).
- Exact `u64` micro-USD `BudgetMeter` (`$75` warn / `$95` hard stop defaults).
