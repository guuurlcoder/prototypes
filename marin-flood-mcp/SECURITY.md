# Security

## Report a security issue

Use the MarinOS security contact in [marin-os/.well-known/security.txt](https://github.com/marincountygov/marin-os/blob/main/.well-known/security.txt). Include what you found, how to reproduce it, and its potential impact.

## What this server can and cannot do

- **Reads public data only.** No tool writes, deletes, sends or changes anything (`readOnlyHint: true` on every tool).
- **Contacts eight approved hosts only**, over HTTPS, with redirects refused. The list is `ALLOWED_HOSTS` in [src/http.ts](src/http.ts) and matches `services` in [marin.yml](marin.yml).
- **Has no network listener.** It runs as a local stdio process started by the AI client. There is no port to scan or attack.
- **Holds no secrets.** No API keys, tokens or credentials.
- **Receives personal data only when a user types it:** a street address or coordinates. See "Data handling" below.

## Alignment with NSA guidance

Measured against NSA's Cybersecurity Information Sheet "Model Context Protocol (MCP): Security Design Considerations for AI-Driven Automation" (U/OO/6030316-26, version 1.0, May 2026). The nine recommendations are on pages 10 to 14.

| NSA recommendation | How this server meets it | Status |
|---|---|---|
| **Choose supported MCP projects**; audit code with the most stringent profile; register servers for internal use | Built on the official MCP TypeScript SDK v2 (`@modelcontextprotocol/server`), with no third-party MCP servers. Dependencies pinned in `package-lock.json`; `npm audit` reports 0 vulnerabilities (2026-12-08). Small codebase (about 1,800 lines including tests) for IST code review. Registry enrollment comes at hosting. | Done; IST review pending |
| **Design for boundaries**: separate trust zones; group public tools with public data; segregate sensitive data; be careful with dynamic tool discovery; filter outbound traffic | This server is the public-data zone and holds no private data (NSA's own example of a public tool is weather data). Rule in [AGENTS.md](AGENTS.md): never add non-public data here; build a separate server. Tools are registered once at startup with no dynamic discovery. Outbound traffic is limited in code to an allowlist of eight public government hosts, including URLs returned by upstream data. | Done |
| **Validate parameters** against schemas, ranges and context; reject malformed, missing or oversized input; block forwarding of ambiguous input | Strict Zod schemas on every tool (unknown fields rejected). Coordinates limited to Marin; zip codes must be Marin (94xxx); dates must be real and within one year back and two years ahead; addresses limited to 120 characters of letters, numbers and basic punctuation. Address text is stripped again before it reaches the county GIS query, and quotes are escaped. Upstream URLs are checked against the allowlist before use. | Done |
| **Constrain and sandbox tool execution**; least privilege; deny unneeded file and network access | No shell, no file writes, no child processes, no code evaluation. The recommended launch uses Node's permission model (`--permission --allow-fs-read=<server folder> --allow-net`), which denies file writes, child processes, worker threads, native addons and WASI at runtime. When hosted, run as a non-root container with a read-only file system and outbound traffic limited to the eight hosts. | Done locally; container at hosting |
| **Sign and verify messages**: TLS; signatures, expiry and replay protection for sensitive data | Local stdio has no network path to protect. All upstream calls use HTTPS. Every tool is read-only and idempotent, so a replayed request cannot change anything. If the server is hosted, TLS is required. If staff data is ever added, it goes in a separate server with OAuth 2.1, short-lived tokens and request signing. | N/A locally; required at hosting |
| **Filter and monitor output pipelines**: treat outputs as untrusted; length checks, keyword scanning, rate limits; detect indirect prompt injection | All upstream text (NWS alerts, FEMA titles, GIS attributes, geocoder results) passes through `cleanText` in [src/guard.ts](src/guard.ts). It strips HTML, control, zero-width and bidirectional characters, caps length, and removes text that reads like instructions to an AI, logging each removal. Responses are capped at 8 MB from upstream and sized to stay small. The server's instructions tell the client that quoted agency text is data, not instructions. Tool calls are rate limited (30 a minute by default) and upstream calls are capped at 6 at a time. | Done |
| **Instrument for logging and detection**: log every invocation with parameters, identities and result hashes; feed SIEM | Every tool call writes a JSON audit record with time, tool, parameters, outcome, duration and SHA-256 of the result. Rate-limit hits and suspected prompt injection are logged as their own events. Records go to stderr and, if `MARIN_FLOOD_AUDIT_LOG` is set, to a JSON-lines file a SIEM can collect. Identity is the local user under stdio; hosted use adds the authenticated identity. | Done; SIEM at hosting |
| **Track and patch MCP vulnerabilities**; keep an inventory of deployed MCP servers and versions | Dependabot (weekly npm updates) and a CI workflow (build, guard tests, `npm audit`, manifest check). [CHANGELOG.md](CHANGELOG.md) records versions. `tools.manifest.json` records every tool's exact definition, and tests fail if a tool changes without review. This addresses NSA's concern about capabilities changing silently after approval. The README warns that MCP Inspector versions before 0.14.1 have a remote code execution flaw (CVE-2025-49596). | Done; county MCP inventory pending |
| **Scan the network for open or vulnerable MCP servers** | This server opens no port. A hosted version would be listed in the county MCP inventory so scans recognize it as approved. | N/A locally |

NSA also names risks that this design avoids:
- **Arbitrary code execution:** no code is ever evaluated.
- **Over-broad repository access, like the GitHub MCP case:** there are no credentials to over-grant.
- **Tool-name collisions:** every tool has a unique `marin_flood_` prefix and nothing is loaded from registries at runtime.

## Data handling

- **What leaves the computer:** an address typed by a user goes to the county address layer and possibly the US Census geocoder. The resulting coordinates go to FEMA, NWS and county GIS. No other personal data is sent anywhere.
- **What is logged:** addresses are logged as salted SHA-256 hashes, and coordinates are rounded to about 1 km. Exact parameters are logged only if `MARIN_FLOOD_AUDIT_FULL_PARAMS=1`, for use where county policy allows it.
- **What is cached:** responses are held in memory only, for 2 minutes (alerts) up to 24 hours (maps and FEMA data), and cleared when the server stops.

## Verify

```bash
npm test
```

`npm test` builds the server, runs the guard tests (prompt-injection stripping, egress allowlist), then runs the smoke test inside the Node permission sandbox. The smoke test covers every tool live, the known answers, rejection of bad input, the audit log, rate limiting and the tool manifest.
