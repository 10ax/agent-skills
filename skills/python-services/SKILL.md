---
name: python-services
description: Use when changing or building a Python service, CLI or MCP server in the personal repos (telegram-photo-vault, ai-digest, nap-radar, wallet-classify, wallet-budget-guard, autobuild, crawler), when writing tests or config, or when a Python test or lint run is failing.
---

# Python services

A family of small services/CLIs that share a shape. Match the existing repo before
imposing anything.

## The shared shape

| Piece | Convention |
|---|---|
| Package | `<pkg>/` (`ai_digest/`, `nap_radar/`, `wallet_classify/`, `autobuild/`) or `app/` + `vault_client/` (telegram-photo-vault) |
| Entrypoints | `bin/` scripts |
| Config | `config.example.toml` committed; the real `*.toml`/secrets never are |
| Tests | `tests/` with pytest; fakes/fixtures where a network or DB is involved |
| Lint | `ruff check` — **error-finder only** (E9 + F), not a formatter |

## Rules

- **Ruff is an error-finder.** It is deliberately narrow so `ruff check .` passes as-is.
  Do not reformat, reorder imports, or widen the select — that is the repo owner's call.
- **Target 3.11** (CI runs 3.11 even where the local venv is 3.14). Do not use 3.12+ syntax.
- **Config lives in TOML**, secrets in env or a file outside the repo. A real config or a
  secret committed is a bug.
- **Verify with `python -m pytest`** (or the repo's test command) and paste the output.
- **Never print a secret, token or API key** — these services talk to Telegram, Wallet and
  flight APIs.

## Delivery

- `systemd --user` units and Hermes cron jobs are the delivery mechanism; a service that
  changes behaviour needs its unit/job revisited, not just its code.
