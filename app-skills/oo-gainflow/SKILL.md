---
name: oo-gainflow
description: "Gainflow (gainflow.ai). Use this skill for ANY Gainflow request — reading, creating, updating, and deleting data. Whenever a task involves Gainflow, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Gainflow"
  author: "OOMOL"
  version: "1.0.0"
  services: ["gainflow"]
  icon: "https://static.oomol.com/logo/third-party/gainflow.svg"
---

# Gainflow

Operate **Gainflow** through your OOMOL-connected account. This skill calls the `gainflow` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Gainflow. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "gainflow" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "gainflow" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `create_monitor` — Start watching a page on a schedule. Changes can be read with list_monitor_events, or sent to a webhook or destination already set up in the Gainflow account. Uses credits on every check until it is paused or deleted. [write]
- `delete_monitor` — Delete a monitor together with its recorded changes. This cannot be undone. [destructive]
- `get_account_balance` — Show the plan and the credits left on the Gainflow account. Free.
- `get_monitor` — Get one monitor with its status and the values it last saw.
- `list_monitor_events` — List what a monitor recorded, newest first: the first version, each change and failed checks.
- `list_monitors` — List the monitors in the Gainflow account.
- `lookup_brand` — Get a company's logos, colors, fonts, social links and company details from its domain, website or work email, with an optional business check that adds industry codes, policies and sanctions screening.
- `map_site` — List the URLs of a website, found through its sitemaps and page links.
- `preview_monitor` — Show what a monitor would watch on a page, the values it sees now, a sample alert and the monthly credits, without saving anything.
- `run_monitor` — Check a monitored page now instead of waiting for the next scheduled check. [write]
- `scrape_url` — Read one web page or PDF as Markdown, HTML, links or images, or pull out chosen fields with a prompt or a JSON Schema.
- `search_web` — Search the web and return pages with an excerpt that answers the query.
- `update_monitor` — Pause, resume or rename a monitor, or change its schedule, alert rule or destinations. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Gainflow state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Gainflow is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/gainflow
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Gainflow homepage: https://gainflow.ai
- API documentation: https://docs.gainflow.ai
