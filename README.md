# Lueira for Claude

Lueira workflows for Claude, on top of the Lueira connector. [Lueira](https://lueira.com/en/) is the booking and
operations platform for activity businesses such as ski schools, surf schools and diving centers.

The plugin adds 14 skills and connects Claude to the hosted Lueira MCP server. That server's tools can send
marketing emails, publish to your online store, delete records, change prices and payment settings, and give or end
people's access. See [What the connected tools can do](#what-the-connected-tools-can-do).

| Skill | What it does |
|-------|--------------|
| `lueira-business-report` | Business reports on orders, bookings, rental stock and instructors |
| `lueira-orders-and-briefings` | Answer questions about bookings, orders, payments and documents, and prepare staff briefings |
| `lueira-customer-management` | Find customers, inspect their orders and booking details, and create, update or delete customer records |
| `lueira-catalog-inventory` | Browse, create, change and delete products, pricing and stock |
| `lueira-pricing` | Set up and change prices for lessons, packages, courses and rental, by season and by group size |
| `lueira-rental-setup` | Set up rental products, sizes, units, barcodes and packs, and check opening hours |
| `lueira-online-store` | Organise the store menu, catalog groups, visibility and blocked days, and find out why customers cannot book |
| `lueira-courses-and-groups` | Create and change courses, groups, days, capacity and instructors per session |
| `lueira-partners-and-commissions` | Create and change partners, partner groups, catalogs and commissions, and report their sales |
| `lueira-instructors-and-staffing` | Manage instructors, qualifications and availability |
| `lueira-product-forms` | Create and change the forms customers fill in at checkout or check-in |
| `lueira-marketing-and-messages` | Prepare customer groups and email campaigns, email templates, and the articles and replies the customer assistant uses |
| `lueira-finance` | Answer questions about payments, VAT and documents, and change cash floats and payment splits |
| `lueira-how-to-answers` | Answer how Lueira works from its own guides |

Everything runs against the one Lueira business you connect, within the permissions you grant. Management
actions are limited to the features enabled for that business. Marketing emails go to that business's customers,
so the content you approve leaves the account.

The plugin does not create, change or cancel orders or bookings, charge cards, take payments, or process
purchases.

## What the connected tools can do

The hosted Lueira server behind the connector has read tools and management tools. Claude can only use the
ones your account's role and the permissions you approve allow, and sensitive groups (for example marketing,
finance, HR and file upload) need their own opt-in permission. Tools that change data are marked as such, so
Claude can ask you before running them, depending on your settings. In plain words, the tools can:

- **Send**: email marketing campaigns to your customers, now or scheduled, and test emails to any address you give
  (`send_email_send`, `schedule_email_send`, `test_email_send`). A sent campaign cannot be recalled. Some changes also
  trigger automatic messages: assigning an instructor to a group lesson session can notify their phone, and moving a
  session reschedules customer reminders. Changes can also update connected marketplaces, your marketing provider and
  your own webhooks.
- **Publish**: show or hide products, activities and locations in your online store; change its navigation, catalogue
  groups and product blocks; publish help-center articles; change the replies your customer assistant sends; upload
  public images. New catalogue groups and example packs are visible straight away.
- **Delete**: customers and their relatives, files and bank accounts; products, packages, prices, stock, courses and
  sessions; instructors, partners and groups; locations, activities, boats, payment methods and VAT types; discount
  codes, forms, articles and reply templates. Treat every deletion as permanent. Orders, payments and invoices cannot
  be deleted.
- **Pay and money settings**: no tool charges a card, records or refunds a payment, or issues an invoice. Tools can
  change what people pay or earn: prices, VAT types, pass fees, discounts (customer and group discounts apply
  automatically), partner commissions, instructor pay rates, payment methods, saved bank accounts and cash floats.
  They can also change how a payment or refund already recorded is split across the items of its order
  (`set_payment_allocations`), which moves no money and replaces the previous split. They can create gift
  vouchers that are redeemable without a payment, and expire or revoke them.
- **Change access**: adding an instructor, or changing their email, lets that address sign in to the instructor app.
  Deleting an instructor, partner or customer ends their access. Tools can create a link to a boat departure that
  shows participants' personal data to anyone who has it, for up to 7 days, and short-lived file download links. They
  cannot manage admin users or roles, or create API keys.

If you only want to read data, approve the read permissions and decline the write ones.

## Install

In Claude Code:

```
/plugin install lueira --marketplace maladetastudio/lueira-claude-plugin
```

## Requirements

An existing Lueira account with API access. Claude asks you to sign in to Lueira and approve the permissions
when you first use the connector.

## Examples

- "Find a customer and show their orders."
- "Show my rental products and stock items."
- "List my instructors."

## What the plugin runs and sends

- It contains no hooks, scripts, executables or bundled packages: only the skill instructions, the icon and
  this configuration.
- `.mcp.json` declares one remote MCP server, `https://api.lueira.com/api/v1/mcp`. Claude connects to it with
  OAuth, so no password, token or API key is stored in the plugin.
- The skills only guide how Claude uses the tools that server exposes. Reads and changes go to Lueira's servers
  through that connection. Marketing campaigns go out through the email provider connected to your Lueira account.

## Support and policies

- Help center: <https://help.lueira.com/en>
- Privacy policy: <https://lueira.com/en/legal/privacy/>
- Terms of service: <https://lueira.com/en/legal/terms/>

## License

Proprietary, see [LICENSE](LICENSE). Use of the Lueira service is covered by the terms above.
