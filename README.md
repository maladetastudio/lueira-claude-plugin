# Lueira for Claude

Lueira workflows for Claude, on top of the Lueira connector. [Lueira](https://lueira.com/en/) is the booking and
operations platform for activity businesses such as ski schools, surf schools and diving centers.

The plugin adds eight skills and connects Claude to the hosted Lueira MCP server. Some of the tools those skills
use change data or send email, as described in "What the connected tools can do" below.

| Skill | What it does |
|-------|--------------|
| `lueira-business-report` | Business reports on orders, bookings, rental stock and instructors |
| `lueira-orders-and-briefings` | Answer questions about bookings, orders, payments and documents, and prepare staff briefings |
| `lueira-customer-management` | Find customers, inspect their orders and booking details, and create, update or delete customer records |
| `lueira-catalog-inventory` | Browse, create, change and delete products, pricing and stock |
| `lueira-courses-and-groups` | Create and change courses, groups, days, capacity and instructors per session |
| `lueira-partners-and-commissions` | Create and change partners, partner groups, catalogs and commissions, and report their sales |
| `lueira-instructors-and-staffing` | Manage instructors, qualifications and availability |
| `lueira-product-forms` | Create and change the forms customers fill in at checkout or check-in |

Everything runs against the one Lueira business you connect, within the permissions you grant. Management
actions are limited to the features enabled for that business. Marketing emails go to that business's customers,
so the content you approve leaves the account.

The plugin does not create, change or cancel orders or bookings, charge cards, take payments, or process
purchases.

## What the connected tools can do

The hosted Lueira server behind the connector has read tools and management tools. Claude can only use the
ones your account's role and the permissions you approve allow, and sensitive groups (for example marketing,
finance, HR and file upload) need their own opt-in permission. Tools that change data are marked as such, so
Claude asks you before running them. In plain words, the tools can:

- **Send**: send, schedule or cancel marketing emails to customer groups (`create_email_send`,
  `send_email_send`, `schedule_email_send`, `cancel_email_send`), including test sends to an address you give.
  No other message is sent on your behalf.
- **Publish**: change what shows in your online store (storefront product blocks, navigation, a product's
  online-store visibility) and edit the replies, summary and suggestions the Lueira customer assistant uses.
- **Delete**: delete catalogue items (activities, products, categories, seasons, locations, meeting points),
  customers' relatives, files and saved bank accounts, partners, instructors, courses and sessions, discount
  codes and reply templates.
- **Pay and money settings**: create, edit or delete payment methods, change pass fee rules, and create, edit,
  expire or revoke gift vouchers. These tools do not charge a card, take or refund a payment, or issue an invoice.
- **Change access**: none. The tools cannot invite or remove users, change roles, or create API keys.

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
  through that connection, and emails you approve are sent by Lueira to the recipients you choose.

## Support and policies

- Help center: <https://help.lueira.com/en>
- Privacy policy: <https://lueira.com/en/legal/privacy/>
- Terms of service: <https://lueira.com/en/legal/terms/>

## License

Proprietary, see [LICENSE](LICENSE). Use of the Lueira service is covered by the terms above.
