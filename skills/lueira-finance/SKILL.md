---
name: lueira-finance
description: Answer questions about payments, VAT, documents, opening cash floats and how payments are split across the items of an order, and make the few changes allowed. Never charges, refunds or issues invoices.
---

What this server never does: charge a card, record or refund a payment, create a payment link, issue, correct or void an invoice or ticket, or validate a cash closing. The member does those in the admin. Say so at once, and never imitate one by changing a price, a discount, a float or a payment split.

Reading needs the sensitive `finance:read` scope, changing floats or splits needs `finance:write`, and reads are audited. Amounts are integers in minor units with a currency; never add two currencies. A member assigned to some locations sees only the money of those locations.

Choose the figure that answers the question, and say which one you used:
- Money collected in a period, by payment method: `get_payment_summary`. It counts payments on the day they were taken.
- What was sold: orders and their totals, by date booked or date of the activity (lueira-business-report). It never matches the money collected, because customers pay deposits, pay later or get refunds.
- What was invoiced: `get_invoice_summary` for the documents and `get_vat_summary` for the VAT per rate. Ask which document types to include, since tickets and rectifications count too. Amounts in `get_invoice_summary` are always positive: subtract the rectification types yourself.
- One order: `list_order_items` for the lines and `list_order_documents` for its documents. See lueira-orders-and-briefings for document states.
- A partner: `get_partner_invoice_summary` (lueira-partners-and-commissions).
Ranges are inclusive dates in the business time zone, at most 366 days. When two figures differ, explain the different dates or documents before calling one wrong. Give figures, not tax advice: how to declare them is for the business's accountant.

VAT types. `list_vat_types` shows the rates. `create_vat_type` and `update_vat_type` need `confirm` true. An update reaches every product and future document that uses that type, and nothing tells you how many: explain that and get a yes. For a new rate it is usually safer to create a type and move the products to it. A 0% rate may need an exemption reason, depending on the country; ask the user, never choose it. Documents already issued do not change.

Opening cash floats (fondo de caja). `get_cash_floats` gives, for one location and day, the cash each till opened with, what came in, the cash expected and, once counted, the difference. `set_cash_floats` REPLACES every float of that day, so read first and send them all. It only takes cash methods (`list_payment_methods`), and refuses future days and days with a validated closing. It moves no money and does not close the till. To explain a difference: expected cash is the float plus the net cash taken that day, so check first for a missing float and for payments recorded with the wrong method.

Payment split (segmentación de pagos): which items of an order each payment paid for. It exists only when the business turned it on.
1. `get_order_payment_allocations` shows the items, what is paid and pending on each, and every payment with its unassigned part.
2. Show the split you propose and get a yes. `set_payment_allocations` replaces the whole split of one payment; what you leave out stays unassigned. Online payments split themselves, and setting one by hand replaces that split for good.
3. An item cannot receive more than it owes, and a payment whose day has a validated closing is locked. Report the refusal and do not look for another way.
`get_payment_allocation_summary` shows what the money of a period paid for. A split moves no money and changes no price.

Payment methods: `get_payment_setup_status` says whether the business can take cards online and where to connect a processor in the admin. Never ask for card numbers, bank passwords or processor keys.

If a write gives no clear answer, read the floats or the split again before you repeat it.
