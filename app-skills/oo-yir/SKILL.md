---
name: oo-yir
description: "Yir (yir.ai). Use this skill for ANY Yir request — reading, creating, updating, and deleting data. Whenever a task involves Yir, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Yir"
  author: "OOMOL"
  version: "1.0.0"
  services: ["yir"]
  icon: "https://static.oomol.com/logo/third-party/yir.svg"
---

# Yir

Operate **Yir** through your OOMOL-connected account. This skill calls the `yir` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Yir. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "yir" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "yir" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `cancel_job` — Cancel a Yir job. Before any channel starts it, nothing is charged; afterwards no further fallback attempts start, and attempts a channel already billed are still charged. [destructive]
- `create_job` — Create a Yir image, video, audio or 3D generation job and return it queued. The job is billed; poll get_job with its id for the result. When an attempt fails and fallback is allowed, Yir retries on another eligible channel inside the same job. [write]
- `get_balance` — Retrieve the USD wallet balance of the Yir account behind the connected API key.
- `get_job` — Retrieve a Yir job with its status and, once it succeeded, the URLs of the generated files.
- `get_model` — Retrieve one Yir model. The pricing view lists each specification with the availability of every channel that serves it and its price where one is published; the contract view lists the input modes, parameters, allowed values and defaults for building a job. Free to call.
- `list_models` — Search the Yir catalog of image, video, audio and 3D generation models by keyword or media kind. Free to call.
- `quote_job` — Estimate the cost of a Yir job before creating it and check that a channel can serve it. Nothing is charged. A quote applies no cost cap, so it cannot confirm that a maxCost passed to create_job fits.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Yir state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Yir is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/yir
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Yir homepage: https://yir.ai
- API documentation: https://yir.ai/docs/reference
