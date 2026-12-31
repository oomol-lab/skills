---
name: oo-bank-of-canada
description: "Bank of Canada (bankofcanada.ca). Use this skill for ANY Bank of Canada request — searching and reading data. Whenever a task involves Bank of Canada, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Bank of Canada"
  author: "OOMOL"
  version: "1.0.0"
  services: ["bank_of_canada"]
  icon: "https://static.oomol.com/logo/third-party/bank_of_canada.png"
---

# Bank of Canada

Operate **Bank of Canada** through your OOMOL-connected account. This skill calls the `bank_of_canada` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Bank of Canada needs no account connection. Assume the oo CLI is installed and signed in. **Do not run `oo auth login` proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "bank_of_canada" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "bank_of_canada" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `get_group_observations` — Get the values of all series in a group, such as FX_RATES_DAILY for every daily exchange rate.
- `get_observations` — Get the values of one or more series. Daily exchange rates are FXUSDCAD, FXEURCAD and so on, monthly averages FXMUSDCAD and yearly ones FXAUSDCAD. The policy interest rate is V39079.
- `search_groups` — Find groups of series that belong together, such as all daily exchange rates. Returns the IDs that get_group_observations needs.
- `search_series` — Find data series by words in their name or description. Returns the IDs that get_observations needs. There are about 16,500 series.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Bank of Canada state — confirm the exact payload and effect with the user before running.**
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

- Bank of Canada homepage: https://www.bankofcanada.ca
- API documentation: https://www.bankofcanada.ca/valet/docs
