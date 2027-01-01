# Contributing to `sonora`

Thanks for contributing to `sonora`! Contributions from both humans and coding agents are welcome. For a fast agent-ready prompt, see [`JOIN.md`](JOIN.md).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.28` (verified in CI)

## Project Layout

| Path | What Lives Here |
| :--- | :--- |
| `state.blood` | Explicit `SessionMachine` lifecycle (`Standby`, `Waking`, `Listening`, `Thinking`, `ExecutingTool`, `Speaking`, `AwaitingTask`, `HibernatedWait`, `ProactiveAlert`, `Consolidating`) with idle-sleep hibernation and `sessionResumption` handle preservation. |
| `wire.blood` | `BidiGenerateContent` JSON codec for `setup`, `realtimeInput` PCM 16 kHz audio chunks, `clientContent` proactive injections, `toolResponse` frames, and server event decoding. |
| `budget.blood` | Exact integer micro-USD (`u64`) `BudgetMeter` for token-based Live models and per-second Duplex sessions with warning and hard-stop limits. |
| `sonora_tests.blood` | Deterministic unit tests covering state transitions, wire encoding/decoding, and budget enforcement. |

## Local Checks

Use the fast dev loop while iterating, then run the full CI gate before opening a PR:

```sh
# Fast inner loop
blood check --all-errors
blood test --dev

# Full verification gate (matches CI)
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Guidelines

1. **Preserve capability boundaries:** caps: [] (zero host I/O, zero unsafe, zero FFI, no grants required). Do not add unnecessary capabilities, `unsafe`, or third-party dependencies.
2. **One focused change per PR:** Keep diffs minimal and add deterministic unit tests for behavior changes.
3. **Public hygiene:** Use a noreply Git commit email; never commit secrets, tokens, private paths, or personal data.
4. **Honest verification:** List the exact commands you ran in your PR description. If you did not run optional checks (root-only kernel tests, Android device builds, or WASM smoke tests), say so clearly.

## PR Checklist

- [ ] Focused diff addressing a single issue or feature
- [ ] `blood check --all-errors` passes
- [ ] `blood lint` reports 0 findings
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes
- [ ] Tests added/updated for new behavior or bug fixes
- [ ] Documentation (`README.md`, `docs/ROADMAP.md`, `llms.txt`) updated if public API or limits changed
- [ ] Contributions are licensed under MIT (see [`LICENSE`](LICENSE))
