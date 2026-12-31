---
name: oo-sharepoint
description: "SharePoint (microsoft.com). Use this skill for ANY SharePoint request — reading, creating, and updating data. Whenever a task involves SharePoint, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "SharePoint"
  author: "OOMOL"
  version: "1.0.0"
  services: ["sharepoint"]
  icon: "https://static.oomol.com/logo/third-party/sharepoint.svg"
---

# SharePoint

Operate **SharePoint** through your OOMOL-connected account. This skill calls the `sharepoint` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected SharePoint. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "sharepoint" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "sharepoint" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `add_table_rows` — Add rows to the end of an Excel table in a document library workbook. Existing rows are kept. Read the table's header with get_worksheet_used_range first to learn the column order. Send all rows in one call. After a timeout, read the table before repeating the call, because the rows may have been added. A read can miss new rows for a few seconds. Fails when someone else has locked the workbook; do not repeat the call until they have released it. For cells that are not in a table, use update_range on the first empty row. [write]
- `create_folder` — Create a folder in a document library. [write]
- `create_list` — Create a list in a SharePoint site. [write]
- `create_list_item` — Add an item to a SharePoint list. [write]
- `create_sharing_link` — Create or reuse a sharing link for a file or folder. For scope=users, grant access to recipients separately. [write]
- `download_file` — Download a document library file into temporary storage, optionally converted to PDF. The result must not exceed 2 GiB.
- `get_current_user` — Get the signed-in Microsoft account.
- `get_item` — Get a file or folder by library and ID, by library and path, or by a sharepoint.com link to it.
- `get_list_item` — Get one SharePoint list item with its column values.
- `get_site` — Get one SharePoint site by its ID or by a URL copied from the browser.
- `get_worksheet_used_range` — Read the used cell range of an Excel worksheet in a document library workbook.
- `list_document_libraries` — List the document libraries of a SharePoint site.
- `list_folder_children` — List the files and folders in a document library folder.
- `list_followed_sites` — List the SharePoint sites the user follows. Microsoft refuses this for an account whose OneDrive has never been opened.
- `list_list_columns` — List the columns of a SharePoint list with their internal names and types.
- `list_list_items` — List or filter the items of a SharePoint list with their column values.
- `list_lists` — List the lists of a SharePoint site.
- `list_table_rows` — Read the rows of an Excel table in a document library workbook.
- `list_workbook_tables` — List the tables of an Excel workbook in a document library.
- `list_workbook_worksheets` — List the worksheets of an Excel workbook in a document library.
- `replace_file` — Overwrite an existing document library file with new content. The file keeps its ID and name. The earlier content can only be restored when the library keeps version history. Fails when the file does not exist. [write]
- `search_files` — Search files and folders by name and content, in one document library or across all SharePoint and OneDrive content the user can open.
- `search_sites` — Find SharePoint sites by keyword.
- `update_list_item` — Change column values of a SharePoint list item. Other columns are kept. [write]
- `update_range` — Overwrite cells of an Excel worksheet in a document library workbook with values or formulas. Read the cells with get_worksheet_used_range first: the change is saved at once and there is no check for edits made since. Cells outside the range keep their content, but formulas that depend on the changed cells recalculate. The answer holds the new cells; a separate read can show the old ones for a few seconds. Fails when someone else has locked the workbook; do not repeat the call until they have released it. [write]
- `upload_file` — Upload a new file to a document library. It never replaces a file. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change SharePoint state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — SharePoint is not connected, or the connection expired or lacks a scope. Connect once (auth type: OAuth2) at:

  ```text
  https://console.oomol.com/connections/sharepoint
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- SharePoint homepage: https://www.microsoft.com/microsoft-365/sharepoint/collaboration
- API documentation: https://learn.microsoft.com/graph/api/resources/sharepoint
