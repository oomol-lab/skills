---
name: oo-world-bank
description: "World Bank (worldbank.org). Use this skill for ANY World Bank request — searching and reading data. Whenever a task involves World Bank, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "World Bank"
  author: "OOMOL"
  version: "1.0.0"
  services: ["world_bank"]
  icon: "https://static.oomol.com/logo/third-party/world_bank.png"
---

# World Bank

Operate **World Bank** through your OOMOL-connected account. This skill calls the `world_bank` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

World Bank needs no account connection. Assume the oo CLI is installed and signed in. **Do not run `oo auth login` proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "world_bank" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "world_bank" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `get_indicator_values` — Get the values of one indicator for some or all countries, such as SP.POP.TOTL for the population or NY.GDP.MKTP.CD for the GDP in US dollars.
- `search_countries` — Find the codes of countries and of groups such as the world, the European Union or all low income countries.
- `search_indicators` — Find indicators by words in their name or description. Returns the IDs that get_indicator_values needs. Searches the World Development Indicators, the main collection with about 1,500 indicators.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change World Bank state — confirm the exact payload and effect with the user before running.**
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

- World Bank homepage: https://www.worldbank.org
- API documentation: https://datahelpdesk.worldbank.org/knowledgebase/articles/889392
