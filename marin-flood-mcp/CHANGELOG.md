# Changelog

## 0.2.0 (2026-12-08)

Security hardening against NSA's MCP security guidance (May 2026) and launch documentation.

- Outbound requests limited to eight approved public government hosts, over HTTPS only, with redirects refused. URLs returned by upstream data are checked too.
- All upstream text cleaned before it reaches the model: HTML, control and hidden characters stripped, length capped, and instruction-like text removed and logged.
- Audit record for every tool call (tool, parameters, outcome, duration, SHA-256 of the result). Addresses are hashed by default.
- Rate limit (30 tool calls a minute by default), upstream concurrency cap and response size cap.
- Stricter inputs: address characters and length, real dates within a window, community names.
- `tools.manifest.json` records every tool definition; tests fail on unreviewed changes.
- Recommended launch inside Node's permission sandbox.
- Guard unit tests and known-answer accuracy checks; `npm test` passing, `npm audit` 0 vulnerabilities.
- Added PROJECT-BRIEF.md, marin.yml, SECURITY.md, AGENTS.md, docs/LAUNCH.md, docs/DATA-SOURCES.md, CI and Dependabot.

## 0.1.0 (2026-12-08)

First prototype: eight read-only tools over NOAA, NWS, FEMA, OpenFEMA, US Census and Marin County GIS public data.
