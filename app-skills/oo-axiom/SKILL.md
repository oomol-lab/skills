---
name: oo-axiom
description: "Axiom (axiom.co). Use this skill for ANY Axiom request — reading, creating, updating, and deleting data. Whenever a task involves Axiom, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Axiom"
  author: "OOMOL"
  version: "1.0.5"
  services: ["axiom"]
  icon: "https://static.oomol.com/logo/third-party/axiom.png"
---

# Axiom

Operate **Axiom** through your OOMOL-connected account. This skill calls the `axiom` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Axiom. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "axiom" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "axiom" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `assign_labels` — Replace all labels of one dashboard, dataset, monitor, or notifier. A label that is not in the list is removed from it, so read the current ones with get_label_assignments first. Axiom skips a label ID that does not exist, so compare labelIds in the answer. The token needs the update capability of the resource, such as monitors|update, and none for labels. [destructive]
- `create_annotation` — Create an annotation, which marks an event, such as a deployment, on the charts of one or more datasets. The datasets must exist. Without time, Axiom uses the time of the request. [write]
- `create_api_token` — Create an API token and get its secret in the field token. Axiom shows the secret only in this answer, so store it in a safe place at once. The secret also becomes part of this conversation. To avoid that, a user can create the token in Axiom under Settings > API tokens. Grant at least one capability, and only capabilities that this connection has itself. The capabilities of a token cannot be changed later. [write]
- `create_correlation_group` — Create a correlation group, which tells Axiom which logs, traces, and metrics datasets belong together. Set at least one dataset. Axiom refuses a slug or a dataset that another group has. [write]
- `create_dashboard` — Create a dashboard. Read an existing dashboard with get_dashboard first, because its document shows what each chart type needs. Axiom refuses a uid that another dashboard has. [write]
- `create_dataset` — Create an Axiom dataset. Its region cannot be changed later. [write]
- `create_group` — Create a group. Its members get the roles of the group in addition to their own role. All roles must exist, and nobody can add themselves as a member. Needs an Enterprise plan or the RBAC add-on. [write]
- `create_label` — Create a label. Use assign_labels to put it on a resource. [write]
- `create_map_field` — Turn a field into a map field. Only events that arrive afterwards are stored that way. [write]
- `create_monitor` — Create a monitor, which runs a query at an interval and notifies its notifiers when the result meets a condition. Set aplQuery or mplQuery, and the fields that belong to the type. Axiom runs the query once before it saves the monitor, and saves nothing when the query fails. [write]
- `create_notifier` — Create a notifier, which sends the notifications of monitors to one channel, such as Slack or email. A monitor uses it when its notifierIds contain the ID. Axiom refuses a channel that is not enabled for the organization, and the Personal plan has only email and Discord. The answer contains the settings of the channel, such as webhook URLs and keys. [write]
- `create_organization` — Create an organization on the Personal plan. The user who owns the token becomes its owner. Axiom limits how many organizations a user can have. The other actions keep working in the organization of this connection, not in the new one. Needs a connection with a personal access token. [write]
- `create_role` — Create a custom role, which is a set of capabilities. Give it to a user with update_user_role, or to a group with create_group or update_group. Needs an Enterprise plan or the RBAC add-on. [write]
- `create_saved_query` — Save an APL query under a name. It belongs to the user of the token. [write]
- `create_user` — Add a user to the organization. Axiom sends an invitation to the email address. Axiom refuses an address that is already a member, and a user above the limit of the plan. To give the role owner, the connection needs the personal access token of an owner. [write]
- `create_view` — Store an APL query as a view. Other queries then use the name of the view in the place of a dataset. The token must be able to query the datasets of the view. The name cannot change later. [write]
- `create_virtual_field` — Add a virtual field to a dataset. Queries can then use its name instead of the expression. Axiom refuses a name that another virtual field of the dataset has, and an expression that is not valid APL. [write]
- `delete_annotation` — Delete an annotation for good. [destructive]
- `delete_api_token` — Delete an API token for good. Every program that uses the token loses access. This includes this connection when it uses that token. [destructive]
- `delete_correlation_group` — Delete a correlation group. The datasets stay, and a new group can use them and the slug. [destructive]
- `delete_dashboard` — Delete a dashboard for good. An integration dashboard cannot be deleted. [destructive]
- `delete_dataset` — Delete an Axiom dataset by ID or unique name, with all of its data, for good. A dataset that another organization shares is only removed from this organization. [destructive]
- `delete_dataset_field` — Delete one field from the schema of a dataset. This cannot be undone: queries no longer find the values that are stored now. New events with the field create it again. The deletion runs in the background and can take hours. Axiom refuses system fields such as _time, map fields, and metrics datasets. It accepts one deletion in 5 minutes for each dataset, so use delete_dataset_fields for several fields. [destructive]
- `delete_dataset_fields` — Delete several fields from the schema of a dataset. This cannot be undone: queries no longer find the values that are stored now. New events with the fields create them again. The deletion runs in the background and can take hours. Axiom refuses system fields such as _time, map fields, and metrics datasets. It accepts one deletion in 5 minutes for each dataset. [destructive]
- `delete_group` — Delete a group for good. Its members lose the roles that the group gave them, and everyone in the organization gets access to the dashboards that the group owned. Axiom refuses to delete a group that has isManaged set to true. Needs an Enterprise plan or the RBAC add-on. [destructive]
- `delete_label` — Delete a label and remove it from every resource that carries it. The resources stay. [destructive]
- `delete_map_field` — Turn a map field back into a normal field. The field and its data stay. [destructive]
- `delete_monitor` — Delete a monitor for good. The token also needs query access to the datasets of the monitor. [destructive]
- `delete_notifier` — Delete a notifier for good. Axiom refuses it while a monitor uses the notifier, so take the ID out of the notifierIds of every monitor first. [destructive]
- `delete_role` — Delete a custom role for good. Users who have the role directly get the built-in role none, which allows nothing. Groups lose the role. Needs an Enterprise plan or the RBAC add-on. [destructive]
- `delete_saved_query` — Delete a saved query. A personal access token can only delete queries of its own user. [destructive]
- `delete_user` — Remove a user from the organization. The Axiom account of the user stays. API tokens that the user created can keep working, so delete them with delete_api_token when they must stop. Axiom refuses to remove the last member. A personal access token can remove an owner only when it belongs to an owner too. [destructive]
- `delete_view` — Delete a view. The datasets stay, but a query that reads the view fails afterwards. The token must be able to query the datasets of the view. [destructive]
- `delete_virtual_field` — Delete a virtual field. The events stay, but a query that uses the field no longer finds it. [destructive]
- `find_metrics` — Find the metrics of a metrics dataset that have a tag with a given value, such as the name of a service.
- `get_annotation` — Get one annotation, which marks an event on the charts of datasets.
- `get_api_token` — Get an active API token with its capabilities and the time of its last use. The secret is not in the answer.
- `get_correlation_group` — Get the name and the datasets of a correlation group.
- `get_current_user` — Get the user who owns the token of this connection, with the role in the organization. Needs a connection with a personal access token.
- `get_dashboard` — Get a dashboard with its document and its version. Read it before you call update_dashboard or update_dashboard_chart. An API token sees only dashboards that are shared with the organization or a group.
- `get_dataset` — Get an Axiom dataset by ID or unique name.
- `get_dataset_field` — Get the type, unit, description, and visibility of one field of a dataset.
- `get_group` — Get a group with its roles and members.
- `get_label` — Get a label with the list of resources that carry it.
- `get_label_assignments` — Get the label IDs of several dashboards, datasets, monitors, or notifiers. An empty list can also mean that the resource does not exist or that the token may not read it.
- `get_monitor` — Get the settings and the latest error of one monitor. The token also needs query access to the datasets of the monitor. Without it, Axiom answers that the monitor does not exist.
- `get_monitor_history` — List the notifications that a monitor sent in a time range, its runs, or both. A monitor without a notifier has no notifications, so ask for its runs. The token also needs query access to the datasets of the monitor.
- `get_mpl_reference` — Get the reference of the Metrics Processing Language (MPL) as Markdown, about 37 KB. Read it before you write a query for run_mpl_query.
- `get_notifier` — Get one notifier. The answer contains the settings of the channel, such as webhook URLs and keys.
- `get_organization` — Get an organization with its plan and limits. The user who owns the token must be a member. Needs a connection with a personal access token.
- `get_role` — Get a custom role with its capabilities and members. Axiom answers 404 for a built-in role such as axiom-admin.
- `get_saved_query` — Get a saved query. To run it, send its APL text and time range to run_apl_query.
- `get_user` — Get one member of the organization with the role.
- `get_view` — Get a view with its APL query. The token must be able to query the datasets of the view.
- `get_virtual_field` — Get the expression, type, unit, and description of a virtual field.
- `ingest_events` — Add events to an events or logs dataset. Needs a connection with an API token, because Axiom accepts no personal access token here. Axiom refuses an event with a time before 1970 or more than 24 hours in the future. It keeps the good events when others fail, so check failed and failures in the result. Check messages too: in a dataset that has reached its limit of fields, Axiom stores the event but drops its new fields for good. Added events cannot be removed one by one. [write]
- `list_annotations` — List the annotations. An annotation marks an event, such as a deployment, on the charts of datasets. Annotations that are older than the longest data retention of the organization are not in the list.
- `list_api_tokens` — List the active API tokens of the organization with their capabilities and the time of their last use. Secrets, expired tokens, and personal access tokens are not in the list.
- `list_correlation_groups` — List the correlation groups, sorted by name. A correlation group tells Axiom which logs, traces, and metrics datasets belong together.
- `list_dashboards` — List the dashboards, sorted by name. Each entry holds the complete document, so a small limit keeps the answer short. An API token sees only dashboards that are shared with the organization or a group.
- `list_dataset_fields` — List the fields of a dataset with their types. Use it before you write an APL query. A token without datasets|read can run the APL query ['web-logs'] | getschema instead. For a metrics dataset, use list_metrics.
- `list_dataset_metric_tag_values` — List the values that a tag has across all metrics of a metrics dataset in a time range.
- `list_dataset_metric_tags` — List the tags that the metrics of a metrics dataset have in a time range.
- `list_datasets` — List Axiom datasets visible to the current token.
- `list_groups` — List the groups of the organization with their roles and members.
- `list_labels` — List the labels of the organization and how many resources carry each one. Dashboards, datasets, monitors, and notifiers can carry labels.
- `list_map_fields` — List the map fields of a dataset. A map field stores its nested keys as one field, which keeps the number of fields low.
- `list_metric_tag_values` — List the values that a tag of one metric has in a time range.
- `list_metric_tags` — List the tags of one metric that have data in a time range.
- `list_metrics` — List the metrics of a metrics dataset that have data in a time range, with their type and unit.
- `list_monitors` — List the monitors with their settings and their latest error, sorted by name. The list has only monitors with at least one dataset that the token may query, so an empty list can mean that the token has no query access. With label and labelIds together, a monitor must match both.
- `list_notifiers` — List the notifiers, sorted by name. A notifier sends the notifications of monitors to one channel, such as Slack or email. The answer contains the settings of the channel, such as webhook URLs and keys.
- `list_organizations` — List the organizations of the user who owns the token, with their plans and limits. An organization that requires SAML sign-in is only in the list when the token has a SAML sign-in. Needs a connection with a personal access token.
- `list_roles` — List the custom roles of the organization with their capabilities and members. The built-in roles axiom-owner, axiom-admin, axiom-user, axiom-read-only, and axiom-none are not in the list.
- `list_saved_queries` — List saved APL queries in the order of their names. A query is left out when the token may not read its dataset. The API of Axiom calls them starred queries.
- `list_users` — List the members of the organization with their roles.
- `list_views` — List the views, also those that another organization shares with this one. A view stores an APL query under a name, and other queries use that name in the place of a dataset.
- `list_virtual_fields` — List the virtual fields of a dataset, sorted by the time of their creation. A virtual field is an APL expression that queries can use like a stored field.
- `regenerate_api_token` — Replace an API token with a new one that has the same capabilities, and get the new secret in the field token. Axiom shows the secret only in this answer, so store it in a safe place at once. The secret also becomes part of this conversation. Every program that uses the old secret loses access at existingTokenExpiresAt. This includes this connection when it uses that token. A token that has an expiration date cannot be regenerated, so use create_api_token for it. [destructive]
- `replace_map_fields` — Replace the list of map fields of a dataset. A field that is not in the list stops being a map field. [destructive]
- `run_apl_query` — Run a query in the Axiom Processing Language (APL) on logs, traces, or events. The query runs in the region of the first dataset that it names, so one query cannot join datasets of two regions. A wildcard, as in union web*, finds only datasets in the default region of the organization. A query that names no dataset, such as one on a wildcard or a view, needs a connection with an edge deployment, unless the organization's own datasets are all in one region. Without limit or take, Axiom returns up to 1,000 rows.
- `run_mpl_query` — Run a query in the Metrics Processing Language (MPL) on a metrics dataset, which has the kind otel:metrics:v1. Find the names with list_metrics and list_metric_tags first.
- `run_query_batch` — Run several APL and MPL queries in one request. All queries must read datasets of the same region. A query that fails gives an error event and does not stop the others.
- `trim_dataset` — Delete the data of a dataset that is older than a given age. The deletion runs in the background. [destructive]
- `update_annotation` — Change the fields of an annotation that you send. All other fields stay. A field cannot be cleared, because Axiom ignores an empty value. [write]
- `update_correlation_group` — Replace a correlation group. Set at least one dataset. A dataset that you leave out is removed from the group. Axiom refuses a slug or a dataset that another group has. [destructive]
- `update_current_user` — Change the name of the user who owns the token of this connection. The answer does not contain the role. Needs a connection with a personal access token. [write]
- `update_dashboard` — Replace the document of a dashboard. What the new document leaves out is lost, so change the document that get_dashboard returned and send all of it, together with its version. Axiom then refuses the update when somebody else saved the dashboard in the meantime. When no dashboard has the UID, Axiom creates one. An integration dashboard cannot be changed. Use update_dashboard_chart to change one chart. [destructive]
- `update_dashboard_chart` — Change some fields of one chart in a dashboard. The other fields and the other charts stay. Send the version that get_dashboard returned. Axiom then refuses the change when somebody else saved the dashboard in the meantime. An integration dashboard cannot be changed. Use update_dashboard to add, remove, or move a chart. [write]
- `update_dataset` — Replace the description and the retention of a dataset. A description that you leave out is cleared, and a retention that you leave out goes back to the default of the plan, which can delete old data. [destructive]
- `update_dataset_field` — Replace the unit, the description, and the visibility of a field. A setting that you leave out is cleared. [destructive]
- `update_group` — Replace the name, the description, the members, and the roles of a group. A setting that you leave out is cleared, so read the group with get_group first. The members stay the same when isManaged is true. Needs an Enterprise plan or the RBAC add-on. [destructive]
- `update_label` — Change the name, the description, and the color of a label on every resource that carries it. Send all three, because Axiom does not say whether it keeps a description or a color that you leave out. [destructive]
- `update_monitor` — Replace the settings of a monitor and clear the current state of its alert. A setting that you leave out goes back to its default, except the labels, so read the monitor with get_monitor and send all settings that must stay. Axiom runs the query once before it saves the monitor, and saves nothing when the query fails. [destructive]
- `update_notifier` — Replace the name, the channel, and disabledUntil of a notifier. A setting that you leave out is cleared, except the labels, so read the notifier with get_notifier and send all settings that must stay. The answer contains the settings of the channel, such as webhook URLs and keys. [destructive]
- `update_organization` — Rename an organization. The user who owns the token must be an owner of the organization. Needs a connection with a personal access token. [write]
- `update_role` — Replace the name, the description, and the capabilities of a custom role. A setting that you leave out is cleared, so read the role with get_role first. The members stay. Needs an Enterprise plan or the RBAC add-on. [destructive]
- `update_saved_query` — Replace the name, the query, the dataset, and the metadata of a saved query. Query options and metadata that you leave out are cleared. A personal access token can only change queries of its own user. [destructive]
- `update_user_role` — Change the role of a member of the organization. Nobody can change their own role. To give or take away the role owner, the connection needs the personal access token of an owner. [write]
- `update_view` — Replace the APL query and the description of a view. A description that you leave out is cleared. The token must be able to query the old and the new datasets of the view. [destructive]
- `update_virtual_field` — Replace a virtual field. A description, type, or unit that you leave out is cleared. A new name or dataset does not give the field a new ID, so keep using the old ID. [destructive]
- `vacuum_dataset` — Remove the fields from the schema of a dataset that no stored event has any more. Events are not deleted. It works once an hour for each dataset and not for metrics datasets. [destructive]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Axiom state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Axiom is not connected, or the connection expired or lacks a scope. Connect once (auth type: API key) at:

  ```text
  https://console.oomol.com/connections/axiom
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Axiom homepage: https://axiom.co
- API documentation: https://axiom.co/docs/restapi/introduction
