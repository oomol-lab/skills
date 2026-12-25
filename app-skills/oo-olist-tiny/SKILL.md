---
name: oo-olist-tiny
description: "Olist Tiny (olist.com). Use this skill for ANY Olist Tiny request — reading, creating, updating, and deleting data. Whenever a task involves Olist Tiny, use this skill instead of calling the API directly."
allowed-tools: [Bash(oo *)]
metadata:
  title: "Olist Tiny"
  author: "OOMOL"
  version: "1.0.0"
  services: ["olist_tiny"]
  icon: "https://static.oomol.com/logo/third-party/olist_tiny.svg"
---

# Olist Tiny

Operate **Olist Tiny** through your OOMOL-connected account. This skill calls the `olist_tiny` connector with the [oo CLI](https://github.com/oomol-lab/oo-cli); OOMOL injects credentials server-side, so you never handle raw tokens.

## Running an action

Assume the user has already installed the oo CLI, signed in, and connected Olist Tiny. **Do not run `oo auth login` or open the connection URL proactively — just run the action.** Fall back to [First-time setup](#first-time-setup) only when a command actually fails with an auth or connection error.

**1. Inspect the contract** to get the authoritative input/output schema before building a payload:

```bash
oo connector schema "olist_tiny" --action "<action_name>"
```

**2. Run the action** with a JSON payload that matches the input schema:

```bash
oo connector run "olist_tiny" --action "<action_name>" --data '<json>' --json
```

- `--data` takes a JSON object string or `@path/to/file.json`; omit it to send `{}`.
- The response is `{ "data": ..., "meta": { "executionId": "..." } }`; the execution id lives under `meta.executionId`.

Each action is listed below with a one-line description; actions that change state carry a `[write]` or `[destructive]` tag. Before constructing `--data`, fetch the action's live schema with `oo connector schema` to get its authoritative input fields.

## Available actions

- `add_all_variant_costs` — Record costs for every variant of a product. [write]
- `add_bulk_product_costs` — Record costs for multiple products. [write]
- `add_crm_markers` — Add CRM topic markers. [write]
- `add_invoice_markers` — Add invoice markers. [write]
- `add_order_markers` — Add order markers. [write]
- `add_payable_markers` — Add payable markers. [write]
- `add_product_attachments` — Add product images or attachments by URL. [write]
- `add_product_costs` — Record product costs. [write]
- `add_product_tags` — Assign product tags. [write]
- `add_purchase_order_markers` — Add purchase order markers. [write]
- `add_quote_markers` — Add quote markers. [write]
- `add_receivable_markers` — Add receivable markers. [write]
- `add_service_order_markers` — Add service order markers. [write]
- `add_shipment_sources` — Add sources to a shipment group. [write]
- `add_variant_costs` — Record variant costs. [write]
- `adjust_stock` — Record a stocktake, receipt or issue for a product. [write]
- `archive_crm_topic` — Archive or restore a CRM topic. [destructive]
- `clear_crm_markers` — Remove all markers from a CRM topic. [write]
- `clear_invoice_markers` — Remove all invoice markers. [write]
- `clear_order_markers` — Remove all order markers. [write]
- `clear_payable_markers` — Remove all payable markers. [write]
- `clear_product_tags` — Remove all tags from a product. [write]
- `clear_purchase_order_markers` — Remove all purchase order markers. [write]
- `clear_quote_markers` — Remove all quote markers. [write]
- `clear_receivable_markers` — Remove all receivable markers. [write]
- `clear_service_order_markers` — Remove all service order markers. [write]
- `complete_dispatch` — Complete dispatch for a shipment group. [write]
- `convert_quote_to_order` — Create a sales order from a quote. [write]
- `convert_service_to_product` — Convert a service into a product. [destructive]
- `create_brand` — Create a brand. [write]
- `create_cash_entry` — Record a cash inflow, outflow or balance. [write]
- `create_category` — Create a category with optional child categories. [write]
- `create_contact` — Create a customer or supplier. [write]
- `create_contact_person` — Add a person to a contact. [write]
- `create_crm_activity` — Schedule a CRM activity. [write]
- `create_crm_note` — Add a note to a CRM topic. [write]
- `create_crm_stage` — Create a CRM stage. [write]
- `create_crm_topic` — Create a CRM topic for a contact. [write]
- `create_order` — Create a sales order, optionally with payment and shipping details. [write]
- `create_payable` — Create an account payable. [write]
- `create_price_list` — Create a price list. [write]
- `create_product` — Create a product, kit or manufactured item with its pricing and stock. [write]
- `create_purchase_order` — Create a purchase order for a supplier. [write]
- `create_quote` — Create a sales quote. [write]
- `create_receivable` — Create an account receivable. [write]
- `create_sales_target` — Set a monthly sales target. [write]
- `create_service` — Create a service. [write]
- `create_service_order` — Create a service order. [write]
- `create_shipment_group` — Group orders, invoices, shipments or packages for dispatch. [write]
- `create_tags` — Create product tags. [write]
- `create_variant` — Add a product variant. [write]
- `delete_cash_entry` — Delete a cash entry. [destructive]
- `delete_category` — Delete a category. [destructive]
- `delete_contact_person` — Delete a contact person. [destructive]
- `delete_crm_activity` — Delete a CRM activity. [destructive]
- `delete_crm_note` — Delete a CRM note. [destructive]
- `delete_crm_stage` — Delete a CRM stage. [destructive]
- `delete_crm_topic` — Delete a CRM topic. [destructive]
- `delete_product` — Delete a product. Linked attachments are deleted by default. [destructive]
- `delete_product_cost` — Delete a product cost entry. [destructive]
- `delete_quote` — Delete a sales quote. [destructive]
- `delete_service` — Delete a service. [destructive]
- `delete_variant` — Delete a product variant. [destructive]
- `delete_variant_cost` — Delete a variant cost entry. [destructive]
- `dispatch_orders` — Complete dispatch for up to ten orders and get label URLs. This may buy postage. Inspect each result for errors. [write]
- `generate_order_invoice` — Generate an invoice from an order. [write]
- `generate_production_order` — Generate production orders from a sales order. [write]
- `generate_service_invoice` — Generate a service invoice for a service order. [write]
- `generate_service_order_invoice` — Generate a fiscal invoice for a service order. [write]
- `get_bank_statement` — Get a bank statement.
- `get_cash_entry` — Get a cash entry.
- `get_category` — Get a category and its children.
- `get_company` — Get details of the connected ERP company.
- `get_contact` — Get customer or supplier details.
- `get_contact_person` — Get a contact person.
- `get_crm_activity` — Get a CRM activity.
- `get_crm_stage` — Get a CRM stage.
- `get_crm_topic` — Get a CRM topic.
- `get_group_labels` — Get shipping label URLs for a group.
- `get_intermediary` — Get an intermediary.
- `get_invoice` — Get fiscal invoice details.
- `get_invoice_item` — Get an invoice line by ID.
- `get_invoice_link` — Get a fiscal invoice link.
- `get_manufacturing_details` — Get components and manufacturing steps.
- `get_order` — Get a sales order with lines, totals and shipping details.
- `get_payable` — Get an account payable.
- `get_payment_method` — Get a payment method.
- `get_picking_task` — Get a picking task.
- `get_price_list` — Get pricing rules and optional exceptions.
- `get_product` — Get product details by ID.
- `get_product_kit` — Get kit components.
- `get_product_tags` — Get tags assigned to a product.
- `get_production_order` — Get a production order.
- `get_purchase_order` — Get a purchase order.
- `get_quote` — Get a sales quote.
- `get_receipt_method` — Get a receipt method.
- `get_receivable` — Get an account receivable.
- `get_service` — Get a service.
- `get_service_invoice` — Get service invoice details.
- `get_service_invoice_link` — Get a service invoice link.
- `get_service_order` — Get a service order.
- `get_shipment_group` — Get a shipment group.
- `get_shipment_labels` — Get shipping label URLs for a shipment.
- `get_shipping_method` — Get a shipping method.
- `get_stock` — Get total and per-warehouse inventory for a product.
- `get_warehouse` — Get a warehouse by ID.
- `list_bank_accounts` — Find bank accounts.
- `list_bank_statements` — Find bank statements by file, account or date.
- `list_brands` — Find product brands.
- `list_cash_balances` — List cash balances by account and date.
- `list_cash_entries` — Find cash entries by account, category, dates or type.
- `list_categories` — Get the product category tree.
- `list_contact_people` — List people associated with a contact.
- `list_contact_types` — Find contact types by name.
- `list_contacts` — Find customers and suppliers by name, code, tax ID or contact details.
- `list_crm_activities` — Find CRM activities by owner, date or completion.
- `list_crm_markers` — List CRM topic markers.
- `list_crm_notes` — List notes on a CRM topic.
- `list_crm_stages` — List CRM stages.
- `list_crm_topics` — Search CRM topics by customer, stage, activity or dates.
- `list_finance_categories` — List income and expense categories.
- `list_financial_accounts` — Find financial accounts.
- `list_intermediaries` — Find intermediaries by name or CNPJ.
- `list_invoice_markers` — List invoice markers.
- `list_invoices` — Find fiscal invoices by order, customer, date or status.
- `list_order_markers` — List order markers.
- `list_orders` — Find sales orders by customer, number, dates, markers or status.
- `list_payable_markers` — List payable markers.
- `list_payable_payments` — List payments for a payable.
- `list_payables` — Find accounts payable by contact, dates or payment status.
- `list_payment_methods` — List payment methods.
- `list_picking_tasks` — List warehouse picking tasks.
- `list_price_lists` — Find price lists by name.
- `list_product_attachments` — List product images and attachments.
- `list_product_changes` — Inspect the change log for a product.
- `list_product_costs` — List product cost entries.
- `list_production_orders` — Find production orders by product, sales order, dates or status.
- `list_products` — Find products by name, code, GTIN, status or price list.
- `list_purchase_order_markers` — List purchase order markers.
- `list_purchase_orders` — Find purchase orders by supplier, date, number or status.
- `list_quote_markers` — List quote markers.
- `list_quote_templates` — List quote templates.
- `list_quotes` — Search sales quotes.
- `list_receipt_channels` — List banks and gateways for receipts.
- `list_receipt_methods` — List receipt methods.
- `list_receivable_markers` — List receivable markers.
- `list_receivable_payments` — List payments for a receivable.
- `list_receivables` — Find receivables by customer, dates, invoice or payment status.
- `list_sales_targets` — List sales targets by salesperson and year.
- `list_sellers` — Find salespeople by name or code.
- `list_service_invoices` — Find service invoices by customer, dates or number.
- `list_service_order_markers` — List service order markers.
- `list_service_orders` — Find service orders by customer, dates, status or number.
- `list_services` — Find services by name, code or status.
- `list_shipment_groups` — List shipment groups by order, invoice, method or date.
- `list_shipping_methods` — List shipping methods.
- `list_stock` — List inventory balances, optionally since a change time.
- `list_stock_movements` — Find product stock movements by date, type or warehouse.
- `list_tag_groups` — Search tag groups.
- `list_tags` — Search tags by text or group.
- `list_users` — Find ERP users by ID, name or type.
- `list_variant_costs` — List variant cost entries.
- `list_warehouses` — List inventory warehouses.
- `post_order_accounts` — Post financial entries for a sales order. [write]
- `post_order_stock` — Post inventory movements for a sales order. [write]
- `post_purchase_accounts` — Post financial entries for a purchase order. [write]
- `post_purchase_stock` — Post purchase inventory to a warehouse. [write]
- `post_service_order_accounts` — Post financial entries for a service order. [write]
- `post_service_order_stock` — Post inventory movements for a service order. [write]
- `remove_price_exception` — Remove a product from a price list. [write]
- `remove_product_attachment` — Remove an attachment from a product. [write]
- `replace_crm_markers` — Replace CRM topic markers. [write]
- `replace_invoice_markers` — Replace invoice markers. [write]
- `replace_order_items` — Replace all order lines. An empty list removes all lines. Olist recalculates totals, taxes and installments. [write]
- `replace_order_markers` — Replace order markers. [write]
- `replace_payable_markers` — Replace payable markers. [write]
- `replace_product_attachments` — Replace all product images and attachments. [write]
- `replace_product_tags` — Replace the product tag set. [write]
- `replace_purchase_order_markers` — Replace purchase order markers. [write]
- `replace_receivable_markers` — Replace receivable markers. [write]
- `replace_service_order_markers` — Replace service order markers. [write]
- `reverse_order_accounts` — Reverse financial postings for a sales order. [destructive]
- `reverse_order_stock` — Reverse inventory postings for a sales order. [destructive]
- `reverse_payable` — Reverse a payable settlement. [destructive]
- `reverse_receivable` — Reverse a receivable settlement. [destructive]
- `settle_payable` — Record payment of a payable. [write]
- `settle_receivable` — Record receipt of a receivable. [write]
- `star_crm_topic` — Star or unstar a CRM topic. [write]
- `update_brand` — Rename a brand. [write]
- `update_cash_entry` — Edit a cash entry. [write]
- `update_category` — Rename or move a category. [write]
- `update_contact` — Update a contact, including its active or deleted status. [destructive]
- `update_contact_crm_status` — Change a contact's CRM status. [write]
- `update_contact_person` — Update a contact person. [write]
- `update_crm_activity` — Update or complete a CRM activity. [write]
- `update_crm_note` — Edit a CRM note. [write]
- `update_crm_stage` — Rename or reorder a CRM stage. [write]
- `update_crm_topic` — Update a CRM topic or move it to another stage. [write]
- `update_invoice_tracking` — Update invoice tracking and shipping details. [write]
- `update_manufacturing_details` — Update components and manufacturing steps. [write]
- `update_order` — Update sales order dates, notes, payments or fiscal operation. [write]
- `update_order_status` — Change sales order status, including cancellation. [destructive]
- `update_order_tracking` — Update order tracking and shipment details. [write]
- `update_payable` — Update a payable or recurring payable. [write]
- `update_picking_status` — Change picking or packing status. [write]
- `update_price_list` — Update a price list. [write]
- `update_product` — Update a product by ID. [write]
- `update_product_costs` — Update product cost entries. [write]
- `update_product_kit` — Update kit components. [write]
- `update_product_price` — Update product pricing. [write]
- `update_purchase_order` — Update purchase order terms, dates and shipping. [write]
- `update_purchase_status` — Change purchase order status, including cancellation. [destructive]
- `update_quote` — Update a sales quote. [write]
- `update_quote_status` — Change the status of a quote. [write]
- `update_receivable` — Update a receivable or recurring receivable. [write]
- `update_sales_target` — Update a sales target. [write]
- `update_service` — Edit service details or mark the service as deleted. [destructive]
- `update_service_order` — Update a service order. [write]
- `update_service_order_status` — Change service order status, including cancellation. [destructive]
- `update_shipment` — Update package and logistics information. [write]
- `update_variant` — Update a product variant. [write]
- `update_variant_costs` — Update variant cost entries. [write]
- `update_variant_price` — Update variant pricing. [write]

## Safety

- Untagged actions are reads (get / list / search) — safe to run directly.
- **Actions tagged `[write]` change Olist Tiny state — confirm the exact payload and effect with the user before running.**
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

- **`scope_missing` / `credential_expired` / `app_not_ready` / `app_not_found`** — Olist Tiny is not connected, or the connection expired or lacks a scope. Connect once (auth type: OAuth2) at:

  ```text
  https://console.oomol.com/connections/olist_tiny
  ```

- **`OOMOL_INSUFFICIENT_CREDIT`** — OOMOL billing stop. Recharge at `https://console.oomol.com/billing/token-recharge` before retrying.

- **HTTP 402 without `OOMOL_INSUFFICIENT_CREDIT`** — the third-party account itself has no active plan or credit. Report the provider error message as is; do not ask the user to recharge OOMOL.

## Resources

- Olist Tiny homepage: https://olist.com/sistema-erp/
- API documentation: https://api-docs.erp.olist.com/documentacao/comecando/criando-um-aplicativo
