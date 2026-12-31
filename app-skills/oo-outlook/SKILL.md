---
name: oo-outlook
description: "Outlook (microsoft.com). Use this skill for ANY Outlook request — reading, creating, updating, and deleting data. Whenever a task involves Outlook, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Outlook"
  author: "OOMOL"
  version: "1.0.7"
  services: ["outlook"]
  icon: "https://static.oomol.com/logo/third-party/Outlook.webp"
---

# Outlook

Operate **Outlook** through your OOMOL-connected account. This skill calls the `outlook` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Outlook. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "outlook" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "outlook" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `add_attachment` — Attach a file from a public URL to a draft without sending it. Files below 3 MiB must fit a 4 MiB JSON request; files from 3 to 150 MiB use an upload session. Mailbox and storage limits apply. [write]
- `archive_message` — Move an Outlook message to the mailbox's Archive folder. Use the returned message ID for subsequent operations. This does not move messages to an Exchange Online archive mailbox. [write]
- `batch_archive_messages` — Move up to 500 Outlook messages to the Archive folder in the same mailbox. Returns each resulting message ID. [write]
- `batch_delete_messages` — Use standard Graph deletion on up to 500 messages. To explicitly move to Deleted Items, use batch_move_messages with destinationId deleteditems. [destructive]
- `batch_get_messages` — Get up to 20 Outlook messages by ID. Returns summary fields unless select requests other fields, such as body.
- `batch_move_messages` — Move up to 500 Outlook messages to the same folder. Use newMessageId from each successful result. [write]
- `batch_update_messages` — Apply the same read state, categories, follow-up flag or Focused Inbox classification to up to 500 messages. [write]
- `copy_message` — Copy an Outlook message to a folder in the same mailbox. Returns the new message; the original is unchanged. [write]
- `create_category` — Create an Outlook master category with a unique name and color. [write]
- `create_draft` — Create a new Outlook draft message with subject, body, recipients, and other writable message properties. [write]
- `create_forward_draft` — Create a draft forwarding a message to the specified recipients without sending it. [write]
- `create_inbox_rule` — Create an inbox rule for organizing future messages. Set isEnabled explicitly; false lets you review before enabling. [write]
- `create_mail_folder` — Create a root or child Outlook mail folder. Hidden status can only be set at creation. [write]
- `create_reply_all_draft` — Create a reply-all draft for the sender and all recipients without sending it. [write]
- `create_reply_draft` — Create a reply draft without sending. Use its returned ID with update_draft or send_draft. [write]
- `delete_attachment` — Remove one attachment from an Outlook message by ID. [destructive]
- `delete_category` — Delete one category from the Outlook master list. [destructive]
- `delete_inbox_rule` — Delete one Outlook inbox rule. This does not undo changes to messages already processed. [destructive]
- `delete_mail_folder` — Delete an Outlook mail folder, including its contents and subfolders, using standard Graph deletion. [destructive]
- `delete_message` — Delete an Outlook message using the standard mailbox deletion operation. To explicitly move a message to Deleted Items, use move_message with destinationId deleteditems. [destructive]
- `download_attachment` — Download a file or the MIME contents of an Outlook item attachment to a temporary URL. Graph does not support downloading reference attachments.
- `forward_email` — Immediately forward an Outlook message to the specified recipients. [write]
- `get_category` — Read one Outlook master category by ID.
- `get_inbox_rule` — Get one Outlook inbox rule by ID.
- `get_mail_folder` — Get an Outlook mail folder by ID or well-known name, including item and child counts.
- `get_mailbox_settings` — Get the current Outlook mailbox settings, including automatic replies, locale, time zone, and working hours.
- `get_message` — Get a single Outlook message by message ID, including message metadata and optional body formatting.
- `get_profile` — Get the current Outlook account profile from Microsoft Graph so you can identify the connected mailbox.
- `list_attachments` — List attachment metadata for an Outlook message, including inline attachments. Use id and name as attachmentId and filename for download_attachment.
- `list_categories` — List the Outlook master categories available for messages and events.
- `list_child_folders` — List the immediate children of an Outlook mail folder. Pass the same parent mailFolderId on every page.
- `list_inbox_rules` — List rules applied to new messages in the Outlook Inbox.
- `list_mail_folders` — List the root-level Outlook mail folders for the connected mailbox, with optional hidden folders and field selection.
- `list_messages` — List Outlook messages from the mailbox or from a specific mail folder, with support for OData filters, sorting, field selection, and pagination.
- `move_mail_folder` — Move an Outlook folder and its contents underneath another folder in the same mailbox. [write]
- `move_message` — Move an Outlook message to another folder in the same mailbox, including Archive or Deleted Items. Use the returned message ID for subsequent operations because moving can change it. [write]
- `reply_all` — Immediately reply to the sender and all recipients of an Outlook message. [write]
- `reply_email` — Reply to an existing Outlook message with either a comment or a replacement body, and optionally add more recipients to the reply. [write]
- `search_messages` — Search Outlook by keyword or KQL (up to 1,000 matches sorted by sent time). Some Exchange search backends reject the immutableId preference or return regular IDs. Retry without it and use get_message with immutableId for stable IDs.
- `send_draft` — Send an existing Outlook draft message by message ID. [write]
- `send_email` — Send a new Outlook email in a single operation, without creating a standalone draft first. [write]
- `set_message_read` — Mark an Outlook message as read or unread. [write]
- `update_category` — Change the color of a master category. Graph does not support renaming categories. [write]
- `update_draft` — Update an existing Outlook draft message. Use this to revise the subject, body, recipients, or other draft-only properties before sending. [write]
- `update_inbox_rule` — Change an inbox rule. Omitted top-level fields stay unchanged. Supply actions, conditions or exceptions in full: each replaces the entire nested object. Rules with unsupported actions can only be disabled. [destructive]
- `update_mail_folder` — Rename an Outlook mail folder. [write]
- `update_mailbox_settings` — Update Outlook mailbox settings such as automatic replies, locale, time zone, working hours, and date or time formatting. [write]
- `update_message` — Change an Outlook message's read state, categories, follow-up flag or Focused Inbox classification. Use update_draft to edit draft content. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Outlook state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Outlook is not connected, or the connection expired or lacks a scope. Connect once (auth type: OAuth2) at:

  ```text
  https://console.oomol.com/connections/outlook
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Outlook homepage: https://www.microsoft.com/microsoft-365/outlook/email-and-calendar-software-microsoft-outlook
- API documentation: https://learn.microsoft.com/en-us/graph/api/resources/mail-api-overview?view=graph-rest-1.0
