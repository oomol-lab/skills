---
name: oo-billionverify
description: "BillionVerify (billionverify.com). Use this skill for ANY BillionVerify request — reading, creating, and updating data. Whenever a task involves BillionVerify, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "BillionVerify"
  author: "OOMOL"
  version: "1.0.0"
  services: ["billionverify"]
  icon: "https://static.oomol.com/logo/third-party/billionverify.svg"
---

# BillionVerify

Operate **BillionVerify** through your OOMOL-connected account. This skill calls the `billionverify` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected BillionVerify. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "billionverify" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "billionverify" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `download_file_results` — Download the result CSV of a finished file verification job as a transit file, optionally filtered by status.
- `get_credit_balance` — Get the credit balance of the connected BillionVerify account. Free.
- `get_file_verification` — Get the status, progress and per-status counts of a file verification job. Can wait up to 90 seconds for the job to finish. Once it has finished, download the results with billionverify.download_file_results.
- `verify_email` — Check whether one email address can receive mail, without sending an email.
- `verify_email_file` — Upload a CSV, XLSX or TXT file of email addresses for asynchronous verification. Returns a task_id to follow with billionverify.get_file_verification. [write]
- `verify_emails` — Verify up to 50 email addresses in one request and return a result for each.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change BillionVerify state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — BillionVerify is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/billionverify
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- BillionVerify homepage: https://billionverify.com
- API documentation: https://billionverify.com/docs/api-reference
