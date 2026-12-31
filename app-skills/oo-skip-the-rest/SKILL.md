---
name: oo-skip-the-rest
description: "Skip The Rest (skiptherest.com). Use this skill for ANY Skip The Rest request — searching and reading data. Whenever a task involves Skip The Rest, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Skip The Rest"
  author: "OOMOL"
  version: "1.0.0"
  services: ["skip_the_rest"]
  icon: "https://static.oomol.com/logo/third-party/skip_the_rest.svg"
---

# Skip The Rest

Operate **Skip The Rest** through your OOMOL-connected account. This skill calls the `skip_the_rest` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Skip The Rest needs no account connection. Assume the oo CLI is installed and signed in. **Do not run `oo auth login` proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "skip_the_rest" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "skip_the_rest" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `compare_tools` — Put two to four tools of one kind beside each other: what each costs in the same case and what each has.
- `find_tools` — Find software by describing a need in words or specifying a kind. Refine the search with filters and see up to three top choices, their prices and other matches.
- `get_cost` — Work out what one tool costs for an exact number of people, which plan that takes, how the amount is made up and what it becomes with more or fewer people.
- `get_tool` — Get everything known about one tool: the verdict, who should and should not take it, every plan, its limits, alternatives and recent changes, with the source of each fact.
- `list_changes` — List what changed at the tools since a day: prices that went up or down, plans that came or went, and tools that stopped.
- `list_kinds` — List the kinds of software that can be compared, such as time tracking or invoicing. Give one kind to also get its tools and the points to filter on in find_tools.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Skip The Rest state — confirm the exact payload and effect with the user before running.**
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

- Skip The Rest homepage: https://skiptherest.com
- API documentation: https://skiptherest.com/api
