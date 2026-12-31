---
name: oo-rizamo
description: "Rizamo (rizamo.com). Use this skill for ANY Rizamo request — reading, creating, updating, and deleting data. Whenever a task involves Rizamo, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Rizamo"
  author: "OOMOL"
  version: "1.0.0"
  services: ["rizamo"]
  icon: "https://static.oomol.com/logo/third-party/rizamo.svg"
---

# Rizamo

Operate **Rizamo** through your OOMOL-connected account. This skill calls the `rizamo` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Rizamo. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "rizamo" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "rizamo" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `create_media` — Add an image, video or PDF from a public address, ready to use in a post when this returns. Media that no post uses within 7 days is deleted. [write]
- `create_post` — Create a post for one or more accounts of a profile, as a draft or scheduled. A draft never goes out on its own: use publish_post to send it now. [write]
- `delete_post` — Delete a post and remove it from the networks that allow it. Each target's removal says what happened. The Rizamo post can be restored for 30 days, but what left a network does not come back. [destructive]
- `get_analytics_overview` — Compare a period with the one before it: views, reach, engagements and followers, by day and by network, with the top posts. Covers every post on the accounts, wherever it was made.
- `get_post` — Get one post with each target's status, its address once live, and why it failed when it did.
- `get_tiktok_creator_info` — Read the posting choices TikTok allows an account right now. TikTok asks apps to show the person the creator's name and these choices before every post.
- `list_accounts` — List the connected social accounts, with the network, handle, status, and the formats and capabilities each one has. Use the IDs as create_post targets.
- `list_discord_channels` — List the channels of a Discord account's server and whether Rizamo can post in each. Every Discord post names one, as options.discord.channelId.
- `list_pinterest_boards` — List the boards a Pinterest account can pin to. Every Pin names one, as options.pinterest.boardId.
- `list_post_performance` — Rank every post published in a period by its results so far, whether it was made in Rizamo or in a network's own app.
- `list_posts` — List the posts made in Rizamo, page by page, filtered by status, profile, account, dates or text. Posts made in the networks' own apps are not included.
- `list_profiles` — List the brands or clients the key can reach, each with its time zone. A post belongs to one profile and goes only to that profile's accounts.
- `list_slack_channels` — List the public channels of a Slack account's workspace. Every Slack post names one, as options.slack.channelId.
- `publish_post` — Publish a post now, on every target that is not live yet, failed ones included; unknown ones are left alone. It answers before the networks do: read get_post until each target is published, failed or unknown. [write]
- `update_post` — Change a draft or scheduled post, schedule a draft, or move a scheduled post back to draft. What is left out stays as it is, but targets, mediaIds and chain replace the whole list. Targets already live do not change. [write]
- `validate_post` — Check a post against every target network's rules without creating it. problems stop it now; for a draft, what would stop it when it goes out comes as warnings instead. Also says what Rizamo will change in the files and what X would charge.

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Rizamo state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Rizamo is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/rizamo
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Rizamo homepage: https://rizamo.com
- API documentation: https://docs.rizamo.com
