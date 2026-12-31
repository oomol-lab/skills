---
name: oo-vobiz
description: "Vobiz (vobiz.ai). Use this skill for ANY Vobiz request — reading, creating, and updating data. Whenever a task involves Vobiz, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Vobiz"
  author: "OOMOL"
  version: "1.0.0"
  services: ["vobiz"]
  icon: "https://static.oomol.com/logo/third-party/vobiz.svg"
---

# Vobiz

Operate **Vobiz** through your OOMOL-connected account. This skill calls the `vobiz` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Vobiz. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "vobiz" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "vobiz" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `create_call` — Place an outbound Vobiz call to a phone number or SIP URI. When the call is answered, Vobiz fetches call instructions (VobizXML) from answerUrl. [write]
- `get_account` — Fetch the profile and call limits of the connected Vobiz account.
- `get_balance` — Fetch the current balance of the connected Vobiz account in one currency.
- `get_call` — Fetch the call detail record of one completed Vobiz call.
- `hangup_call` — End a Vobiz call that is in progress. [write]
- `list_calls` — List completed Vobiz calls (call detail records) with optional number, date, direction, and pagination filters.
- `list_phone_numbers` — List the phone numbers rented by the connected Vobiz account.
- `list_recordings` — List call and conference recordings on the connected Vobiz account, newest first.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Vobiz state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Vobiz is not connected, or the connection expired or lacks a scope. Connect once (auth type: custom credential) at:

  ```text
  https://console.oomol.com/connections/vobiz
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Vobiz homepage: https://www.vobiz.ai
- API documentation: https://www.vobiz.ai/docs
