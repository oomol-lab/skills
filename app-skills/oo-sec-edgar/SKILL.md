---
name: oo-sec-edgar
description: "SEC EDGAR (sec.gov). Use this skill for ANY SEC EDGAR request — searching and reading data. Whenever a task involves SEC EDGAR, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "SEC EDGAR"
  author: "OOMOL"
  version: "1.0.0"
  services: ["sec_edgar"]
  icon: "https://static.oomol.com/logo/third-party/sec_edgar.svg"
---

# SEC EDGAR

Operate **SEC EDGAR** through your OOMOL-connected account. This skill calls the `sec_edgar` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected SEC EDGAR. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "sec_edgar" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "sec_edgar" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `get_company` — Get the SEC profile of a company or other filer, with its industry, tickers, fiscal year end, addresses and former names.
- `get_company_concept` — Get every value a company has reported for one figure, such as net income, newest first. Use list_company_concepts to find the tag.
- `get_frame` — Compare one figure across all companies for one calendar period, such as total assets at the end of a quarter, sorted by value.
- `list_company_concepts` — List the figures a company has reported, such as revenue, debt or shares outstanding, with the XBRL tags needed to read them. Tags in current use come first.
- `list_filings` — List the filings of a company, newest first, with links to the documents. Can be filtered by form type, such as 10-K, 10-Q or 8-K, and by filing date.
- `search_companies` — Find listed companies by ticker symbol or by a part of their name. Returns the CIK that the other SEC EDGAR actions need.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change SEC EDGAR state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — SEC EDGAR is not connected, or the connection expired or lacks a scope. Connect once (auth type: custom credential) at:

  ```text
  https://console.oomol.com/connections/sec_edgar
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- SEC EDGAR homepage: https://www.sec.gov/search-filings
- API documentation: https://www.sec.gov/search-filings/edgar-application-programming-interfaces
