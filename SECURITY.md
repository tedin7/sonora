# Security Policy

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories at:
<https://github.com/tedin7/sonora/security/advisories/new>

## Security Model

- Core `sonora` declares `caps: []` — zero network, filesystem, environment, or FFI access, and zero `unsafe`.
- Keep API keys strictly inside the host transport layer; never log full WebSocket URLs returned by `bidi_ws_path` / `interactions_ws_path` / `flash_rest_path` since they include the query key parameter.

## Supported Versions

The latest release (`v0.1.x`) receives fixes.
