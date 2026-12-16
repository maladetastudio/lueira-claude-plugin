---
name: lueira-partners-and-commissions
description: Set up distribution partners and partner groups, their catalogs and commissions, and report what they sold and were invoiced. Can change commissions and delete partners, which ends their portal login.
---

A partner is a distribution channel that sells the business's products and earns a commission. Partners can belong to a partner group that shares a catalog and a default commission. Read first: `list_partners` (filter by `q` or `partner_group_id`), `get_partner`, `list_partner_groups`, `get_partner_group`, `list_partner_catalog_items`.

The commission a sale earns is resolved from the most specific place down: the catalog item's own commission, then the partner's `default_commission_percentage`, then its group's default. Percentages are 0 to 100. To remove a partner's own default so it falls back to the group's, send `clear_default_commission_percentage=true` (it is not the same as sending 0, which means the partner earns nothing). To take a partner out of its group send `partner_group_id` "none". Say which level you are changing.

Catalog: `add_partner_catalog_item` adds a product of one of these types: GROUP_LESSON, PRIVATE_LESSON, RENTAL, BUNDLE (rental bundle), PACKAGE (group lesson package), COURSE or PASS. Use `partner_group_id` instead of `partner_id` to fill a group's shared catalog. Prices can inherit the product's own (`price_override_mode` INHERIT clears any stored override) or carry a schema or matrix: follow the price rules of the product type and send complete values. `limit_store_to_catalog` makes the online store show only the partner's catalog to visitors arriving through its link.

Deletes are one-way through this interface. Deleting a partner stops new orders choosing it and releases its portal login, deleting a partner group makes its partners sell from their own catalog again, and removing a session price override loses the price. Reseller partners (those that resell another tenant's products) are refused some edits. Name the exact record, say what it will stop, and get the user's yes first.

Reporting separates two things; never mix them:
- Sales (`get_partner_sales_summary`, orders scope): one row per order item with the item total and the commission applied. Filter by reservation date (`created_from`, `created_to`) or activity date (`starts_from`, `starts_to`), giving both ends of a pair, dates in the tenant's timezone.
- Invoicing (`get_partner_invoice_summary`, `list_partner_documents`, finance scope): only issued invoices and corrections addressed to the partner, with the commission deducted and the gross amount before it. Drafts and voided documents never appear, so the invoiced total can be lower than the sales total for the same period. Explain the difference instead of calling one of them wrong.

Money is in minor units with its currency (cents for EUR); add only the same currency. A partner's fiscal data is sensitive: the tax ID is only ever shown masked, and you never ask for or write bank details.
