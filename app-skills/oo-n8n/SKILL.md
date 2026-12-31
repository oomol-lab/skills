---
name: oo-n8n
description: "n8n (n8n.io). Use this skill for ANY n8n request — reading, creating, updating, and deleting data. Whenever a task involves n8n, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "n8n"
  author: "OOMOL"
  version: "1.0.6"
  services: ["n8n"]
  icon: "https://static.oomol.com/logo/third-party/n8n.svg"
---

# n8n

Operate **n8n** through your OOMOL-connected account. This skill calls the `n8n` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected n8n. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "n8n" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "n8n" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `activate_workflow` — Activate a workflow through the legacy endpoint. For newer instances use publish_workflow. [write]
- `archive_workflow` — Archive an n8n workflow. [destructive]
- `cancel_test_run` — Cancel a running Evaluation test run. [destructive]
- `clear_data_table_rows` — Permanently delete all rows from an n8n data table while retaining its columns. [destructive]
- `create_credential` — Create an n8n credential from write-only data and return metadata only. [write]
- `create_data_table` — Create an n8n data table with columns. [write]
- `create_data_table_column` — Add a column to an n8n data table. [write]
- `create_folder` — Create a top-level or nested folder in an n8n project. [write]
- `create_project` — Create an n8n team project. [write]
- `create_tag` — Create an n8n tag. [write]
- `create_test_run` — Start an Evaluation test run for a workflow configured with an Evaluation Trigger. [write]
- `create_variable` — Create an n8n variable for workflow runtime configuration. [write]
- `create_workflow` — Create a workflow in a project or folder without publishing it. [write]
- `deactivate_workflow` — Deactivate a workflow through the legacy endpoint. For newer instances use unpublish_workflow. [destructive]
- `delete_credential` — Delete a credential. Workflows using it may stop working. [destructive]
- `delete_data_table` — Delete an n8n data table. [destructive]
- `delete_data_table_column` — Delete a column from an n8n data table. [destructive]
- `delete_data_table_rows` — Delete rows matching a filter from an n8n data table, with optional preview and return data. [destructive]
- `delete_execution` — Delete one n8n execution record. [destructive]
- `delete_folder` — Delete a folder. Without transferToFolderId n8n archives its workflows at the project root and deletes child folders. [destructive]
- `delete_project` — Delete an n8n project and its contents. [destructive]
- `delete_tag` — Delete an n8n tag. [destructive]
- `delete_variable` — Delete an n8n variable. [destructive]
- `delete_workflow` — Permanently delete an n8n workflow. Check dependencies and archive it first if required by the instance. [destructive]
- `discover_capabilities` — Discover API operations and optional request schemas visible to the current API key.
- `generate_audit` — Generate a read-only security audit report for selected n8n categories.
- `get_credential` — Get credential metadata by ID without stored values.
- `get_credential_dependencies` — List workflows and agents that use a credential before changing or deleting it.
- `get_credential_schema` — Get the JSON Schema for the fields of an n8n credential type.
- `get_data_table` — Retrieve one n8n data table by ID. Older IDs rejected by the detail route need dataTable:list for a filtered lookup.
- `get_data_table_dependencies` — List workflows using an n8n data table.
- `get_execution` — Retrieve one n8n execution by ID.
- `get_execution_tags` — Get annotation tags attached to an n8n execution.
- `get_folder` — Read folder details and counts of contained workflows and subfolders.
- `get_insights_summary` — Retrieve n8n insights summary metrics for a time range and project.
- `get_tag` — Get an n8n tag by ID.
- `get_test_run` — Retrieve one Evaluation test run and its aggregated result.
- `get_user` — Look up an n8n user by ID or email, optionally including their role.
- `get_workflow` — Retrieve one n8n workflow by ID.
- `get_workflow_dependencies` — List linked credentials, tables, workflows and agents for a workflow.
- `get_workflow_history` — List saved versions of an n8n workflow with cursor pagination.
- `get_workflow_publication_status` — Inspect trigger activation for the latest publication. Requires an instance with asynchronous publishing.
- `get_workflow_tags` — Get tags attached to an n8n workflow.
- `get_workflow_version` — Read a historical workflow version including its nodes and connections.
- `insert_data_table_rows` — Insert rows into an n8n data table. [write]
- `list_community_packages` — List installed community node packages, their nodes and available updates.
- `list_credentials` — List credential metadata and project shares without secret values.
- `list_data_table_columns` — List columns in an n8n data table. Older IDs rejected by the columns route need dataTable:list for a filtered lookup.
- `list_data_table_rows` — List rows in an n8n data table with filters, search, and sorting.
- `list_data_tables` — List n8n data tables with optional filters and cursor pagination.
- `list_executions` — List n8n executions with optional status, workflow, project, time and data-size filters.
- `list_folders` — List folders in a project using filters, field selection, sorting and offset pagination.
- `list_project_users` — List project members and their roles with cursor pagination.
- `list_projects` — List n8n projects with cursor pagination.
- `list_tags` — List n8n tags with cursor pagination.
- `list_test_cases` — List per-case results for an Evaluation test run.
- `list_test_runs` — List Evaluation test runs for a workflow.
- `list_users` — List n8n users with optional project filter and role information.
- `list_variables` — List n8n variables with optional filters and cursor pagination.
- `list_workflows` — List n8n workflows with optional filters, offset pagination and cursor pagination.
- `publish_workflow` — Publish a workflow or a specific saved version. Check publication status for asynchronous trigger activation. [write]
- `retry_execution` — Retry one n8n execution. [write]
- `stop_execution` — Stop one running n8n execution. [destructive]
- `stop_executions` — Stop multiple n8n executions using status and time filters. [destructive]
- `test_credential` — Ask n8n to contact the external service using a stored credential. Returns only the test status. [write]
- `transfer_credential` — Transfer a credential to another n8n project. [write]
- `transfer_workflow` — Transfer a workflow to another n8n project. [write]
- `unarchive_workflow` — Unarchive an n8n workflow. [write]
- `unpublish_workflow` — Unpublish a workflow and stop its triggers. [destructive]
- `update_credential` — Patch credential metadata or rotate its data. Set credential.isPartialData to merge data instead of replacing it. [write]
- `update_data_table` — Rename an n8n data table. [write]
- `update_data_table_column` — Rename or reorder an n8n data table column. [write]
- `update_data_table_rows` — Update rows in an n8n data table by filter. [write]
- `update_execution_tags` — Replace annotation tags attached to an n8n execution. [destructive]
- `update_folder` — Rename a folder or move it to another parent within its project. [write]
- `update_project` — Rename an n8n project. [write]
- `update_tag` — Update an n8n tag. [write]
- `update_variable` — Update an n8n variable value. [write]
- `update_workflow` — Replace a workflow definition. Saves a draft by default; opt in to republish an already published workflow. [write]
- `update_workflow_tags` — Replace tags attached to an n8n workflow. [destructive]
- `upsert_data_table_row` — Upsert one row in an n8n data table by filter. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change n8n state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — n8n is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/n8n
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- n8n homepage: https://n8n.io
- API documentation: https://docs.n8n.io/api/api-reference/
