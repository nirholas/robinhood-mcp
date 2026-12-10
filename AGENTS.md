# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

Model Context Protocol servers for the official Robinhood Crypto Trading API - the credentialed brokerage API at trading.robinhood.com, documented at docs.robinhood.com/crypto/trading.

- Source: https://github.com/nirholas/robinhood-mcp
- Primary language: TypeScript
- License: Apache License 2.0 (see the LICENSE file)

## Repository layout

- `src/bin/`: entry points for `robinhood-mcp` (data server), `robinhood-mcp-trading`, `robinhood-mcp-daemon` and `robinhood-keygen`.
- `src/shared/`: signed API client (`client.ts`, `signer.ts`), config, and the single `Executor` (`executor.ts`) that every order passes through, plus the kill switch and execution-mode policy.
- `src/tools/`: one file per module (`market`, `orders`, `algo`, `portfolio`, `risk`, `journal`, `ops`, `devtools`) and `registry.ts`, which selects modules from `ROBINHOOD_MCP_MODULES`.
- `src/engine/`: durable job store (SQLite via `node:sqlite`), supervisor, and `strategies/` with the 13 synthetic order types.
- `src/analytics/`: FIFO cost basis and risk-based sizing.
- `tests/`: Vitest suites, no network. `tests/api.live.test.ts` is opt-in (`npm run test:live`, read-only).
- `docs/`: GitHub Pages site (`index.html`, the Ed25519 signing bench) plus `tools.md` and `architecture.md`.
- `plugins/robinhood-crypto-mcp/` and `.claude-plugin/`: Claude Code plugin for the read-only server.

## Setup

```bash
npm install
```

Requires Node.js `^22.20.0 || >=24.5.0`.

## Commands

| Task | Command |
|---|---|
| build | `npm run build` |
| test (no network, no credentials) | `npm test` |
| typecheck | `npm run typecheck` |
| launch both built servers over stdio and list their tools | `npm run smoke` |
| run the read-only server from source | `npm run dev:data` |

## Rules for changes

- Robinhood has no sandbox. Never place a real order from a test, script or example, and never put an API key or private key in the repo or in logs.
- Spend caps, the allowlist, buy-only and the kill switch are enforced inside `Executor`. New order paths must go through it, never around it.
- The data server must stay unable to trade: mutating modules (`orders`, `algo`, `risk`) are refused there.
- Order submission is reserve, submit, settle, with retries disabled on the submit. Do not resubmit a pending intent under a new id.
- Responses are passed through as Robinhood sends them. Do not remap field names.
- Tool counts in the README and `docs/tools.md` come from `npm run smoke`. Update them when a tool is added or removed.

## Conventions

- TypeScript runs in strict mode; do not loosen `tsconfig.json` to make an error go away.
- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/robinhood-mcp/issues
- Questions and ideas: https://github.com/nirholas/robinhood-mcp/discussions
- Security issues: report privately at https://github.com/nirholas/robinhood-mcp/security/advisories/new, never in a public issue.
