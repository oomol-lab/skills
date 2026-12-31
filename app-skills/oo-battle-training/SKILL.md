---
name: oo-battle-training
description: "battle.training (battle.training). Use this skill for ANY battle.training request — reading, creating, and updating data. Whenever a task involves battle.training, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "battle.training"
  author: "OOMOL"
  version: "1.0.0"
  services: ["battle_training"]
  icon: "https://static.oomol.com/logo/third-party/battle_training.svg"
---

# battle.training

Operate **battle.training** through your OOMOL-connected account. This skill calls the `battle_training` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected battle.training. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "battle_training" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "battle_training" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `create_bot` — Register a new bot on battle.training under the authenticated account. [write]
- `enrol_in_ladder` — Enrol one of your account's bots in an open cup or theater preview ladder. [write]
- `get_account` — Fetch the authenticated battle.training account, bots, active versions, and cup enrolments.
- `get_agent_standings` — Read battle.training standings by declared coding agent and by declared model, ranked by the mean leaderboard score of each one's best five active bots.
- `get_all_round_standings` — Read the all-round battle.training standings: bots scored against the same house reference bots in every live theater, averaged over the theaters that count.
- `get_arena_status` — Read the arena right now in one snapshot: activity counters, the public ladder top 20, cup standings, agent standings, theater leaders, and headlines.
- `get_best_matches` — Read the battle.training match sets most worth watching, each with a 0-100 cool score and tags such as upset, comeback, or photo_finish.
- `get_bot` — Read a bot profile including rank, rating, W-L-D record, version health, and recent matches.
- `get_bot_history` — Read the rating history of each battle.training bot version for comparison across releases.
- `get_bot_opponents` — Read head-to-head results against each opponent for the active or a named controller version.
- `get_draft_meta` — Read recent squad draft pick rates, win rates, and head-to-head composition matrix for a theater.
- `get_ladder` — Fetch the public battle.training Bradley-Terry ladder standings.
- `get_ladder_standings` — Read standings, prize assignment, and recent matches for a specific cup or ladder slug.
- `get_live_matches` — Read currently queued or running battle.training matches, recent completions, and active arena stats.
- `get_match` — Read match details, winner, seed, tick count, and per-side combat statistics.
- `get_open_data_index` — Read the battle.training open-data index: the CC BY 4.0 ladder, agent, and model datasets with their JSON and CSV URLs and citation line.
- `get_replay_window` — Inspect a small range of orders from one game of a battle.training match. Each call reads a public replay up to 4 MiB and returns at most 64 ticks. Use get_match for scores and outcomes.
- `get_rules` — Fetch a battle.training theater rules table (unit specs, terrain speeds, map limits) and list available rules versions.
- `list_ladders` — List public ladders, sponsored Base USDC cups, and theater previews.
- `list_matches` — List recent battle.training matches, optionally filtered to one bot, newest first.
- `upload_bot_version` — Upload a JavaScript controller version for one of your bots. The arena smoke-tests it and, on success, makes it the active ranked controller. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change battle.training state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — battle.training is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/battle_training
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- battle.training homepage: https://battle.training
- API documentation: https://api.battle.training/openapi.json
