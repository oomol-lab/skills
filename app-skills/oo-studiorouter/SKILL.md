---
name: oo-studiorouter
description: "Studio Router (studiorouter.com). Use this skill for ANY Studio Router request — reading, creating, and updating data. Whenever a task involves Studio Router, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Studio Router"
  author: "OOMOL"
  version: "1.0.0"
  services: ["studiorouter"]
  icon: "https://static.oomol.com/logo/third-party/studiorouter.svg"
---

# Studio Router

Operate **Studio Router** through your OOMOL-connected account. This skill calls the `studiorouter` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Studio Router. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "studiorouter" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "studiorouter" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `create_job` — Create a Studio Router video, image or audio generation job and return it queued. The job is billed and cannot be canceled once created; call estimate_cost first for its price and poll get_job with its id for the result. [write]
- `estimate_cost` — Validate a Studio Router generation and estimate its cost in USD before creating it. Nothing is created or charged.
- `get_balance` — Retrieve the prepaid USD balance of the Studio Router account behind the connected API key.
- `get_job` — Retrieve a Studio Router job with its status, cost and, once it succeeded, the URLs of its files.
- `get_model` — Retrieve one Studio Router model with the inputs, options, allowed values, defaults, providers and current prices of each mode. Read it before building a job. Free to call.
- `list_models` — Search the Studio Router catalog of video, image and audio generation models. Free to call.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Studio Router state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Studio Router is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/studiorouter
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Studio Router homepage: https://studiorouter.com
- API documentation: https://studiorouter.com/docs
