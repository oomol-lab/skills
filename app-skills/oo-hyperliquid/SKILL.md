---
name: oo-hyperliquid
description: "Hyperliquid (hyperliquid.xyz). Use this skill for ANY Hyperliquid request — searching and reading data. Whenever a task involves Hyperliquid, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Hyperliquid"
  author: "OOMOL"
  version: "1.0.0"
  services: ["hyperliquid"]
  icon: "https://static.oomol.com/logo/third-party/hyperliquid.png"
---

# Hyperliquid

Operate **Hyperliquid** through your OOMOL-connected account. This skill calls the `hyperliquid` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Hyperliquid needs no account connection. Assume the oo CLI is installed and signed in. **Do not run `oo auth login` proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "hyperliquid" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "hyperliquid" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `get_account` — Get a Hyperliquid account's perpetuals margin summary and open positions on one perp dex, plus its spot token balances, which are the same whichever dex is chosen.
- `get_fills` — List a Hyperliquid account's trade fills: the most recent fills newest first, or with startTime, the fills in a time range oldest first. Each response holds at most 2000 fills and only the 10000 most recent fills are available; page a range by passing the last fill's time as the next startTime and skipping fills already seen, by tid, since the range start is inclusive.
- `get_mids` — Get the current mid price of every Hyperliquid coin on one perp dex, keyed by coin name. Spot pairs are included only when dex is omitted.
- `get_open_orders` — List a Hyperliquid account's resting orders on one perp dex with their order type, time in force, and trigger details. Spot orders are included only when dex is omitted.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Hyperliquid state — confirm the exact payload and effect with the user before running.**
- **Actions tagged `[destructive]` remove or overwrite data — always confirm the target and get explicit approval first.**

## First-time setup

These are **one-time** steps — do not repeat them on every call. Run a step only when a command fails for the matching reason.

- **`oo: command not found`** — install the oo CLI (other platforms: <https://cli.oomol.com/install-guide.md>):

  ```bash
  curl -fsSL https://cli.oomol.com/install.sh | bash    # macOS / Linux
  ```

  ```powershell
  irm https://cli.oomol.com/install.ps1 | iex           # Windows PowerShell
  ```

- **Not signed in / authentication error** — sign in to your OOMOL account once:

  ```bash
  oo auth login
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Hyperliquid homepage: https://hyperliquid.xyz
- API documentation: https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint
