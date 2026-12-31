---
name: oo-darkeye
description: "DarkEye (darkeye.io). Use this skill for ANY DarkEye request — searching and reading data. Whenever a task involves DarkEye, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "DarkEye"
  author: "OOMOL"
  version: "1.0.0"
  services: ["darkeye"]
  icon: "https://static.oomol.com/logo/third-party/darkeye.png"
---

# DarkEye

Operate **DarkEye** through your OOMOL-connected account. This skill calls the `darkeye` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected DarkEye. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "darkeye" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "darkeye" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `breach_house_get_record` — Get one Breach House record by category and id. Ransomware victims accept the numeric id or the alphanumeric victim id.
- `breach_house_search` — Search Breach House for ransomware victims, data breaches, leads and stealer logs that match a text, company or domain. Each record says which category it came from.
- `hibr_domain_overview` — Summarize the exposure of a domain in HaveIBeenRansom: stealer log, breach and ransomware totals with top URLs and users. Tokens without the enterprise license receive a demo response, flagged by isDemo.
- `hibr_search_metadata` — Search HaveIBeenRansom listing metadata (company, group, date, country) for a term, without the leaked records themselves. Results are paginated, 20 per page.
- `hibr_search_records` — Search the records of HaveIBeenRansom ransomware leaks and data breaches for a term. Needs a paid HaveIBeenRansom plan. Pages are walked with the searchAfter cursor.
- `hibr_search_stealers` — Search HaveIBeenRansom stealer logs for a term. The mode in the response says how items are shaped: fragments (one credential each), documents (raw documents) or stealers (one infected machine each, for country searches). Needs a paid HaveIBeenRansom plan.
- `search_exposure` — Search an email address or a domain across DarkEye products. HaveIBeenRansom is searched for ransomware and breach listings and Breach House for ransomware, breach, lead and stealer listings. Only products with a configured API key are queried, and every record says which product and category it came from.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change DarkEye state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — DarkEye is not connected, or the connection expired or lacks a scope. Connect once (auth type: custom credential) at:

  ```text
  https://console.oomol.com/connections/darkeye
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- DarkEye homepage: https://darkeye.io
- API documentation: https://haveibeenransom.com/howapi
