# Picnic connector for Claude (MCP on Netlify)

A small, self-hosted **MCP connector** that lets Claude — or any other AI assistant that supports remote MCP
servers — work with your own [Picnic](https://picnic.app) account: search products, look at promotions and your
order history, and fill your cart.

**It can never place an order or pay.** You always check out yourself in the Picnic app.

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/juggler0/picnic-connector)

> Unofficial project. Not affiliated with or endorsed by Picnic. It uses the unofficial
> [picnic-api](https://github.com/MRVDH/picnic-api) library, which talks to the same endpoints as the Picnic app.
> Picnic can change those at any time. Use at your own risk.

---

## How it works

```
Your AI assistant (Claude chat, a scheduled task, …)
   │  connector URL that contains your secret key
   ▼
Your own Netlify project (free plan is enough)
   ├─ public/index.html               login page: one-time Picnic login + SMS code
   ├─ netlify/functions/login.mts     handles that login and stores Picnic's login token
   ├─ netlify/functions/mcp.mts       the connector: checks the key, runs a tool
   ├─ netlify/lib/tools.mts           all tools (what the AI can do)
   └─ netlify/functions/history-sync.mts   optional: copies your order history to Notion
   │
   ▼
Picnic
```

Everyone runs **their own copy**: their own Netlify project, their own secret key, their own Picnic login.
Nothing is shared with the author of this repository or with other users.

## Tools

| Read-only | Changes something |
|---|---|
| `picnic_status`, `picnic_get_cart` | `picnic_add_to_cart` |
| `picnic_search`, `picnic_product`, `picnic_favorites` | `picnic_remove_from_cart` |
| `picnic_promotions`, `picnic_promotion_group` | `picnic_clear_cart` (only on explicit request) |
| `picnic_order_history`, `picnic_order_details`, `picnic_purchase_stats` | `picnic_set_delivery_slot` (choosing a slot is not ordering) |
| `picnic_next_delivery` | |
| `picnic_saved_recipes`, `picnic_recipe` | |
| `menu_list_weeks`, `menu_get_week`, `menu_get_updates` | `menu_put_week`, `menu_put_groceries`, `menu_mark_updates_processed` |

Deliberately **not** included: checkout, payment and cancelling orders.

---

## Set up your own copy (about 15 minutes)

You need: a free [Netlify](https://netlify.com) account, a free GitHub account, your Picnic account and phone (for the SMS code).

### 1. Make a secret key
This key protects your connector. Make a long random one (at least 32 characters), for example:

- Mac/Linux terminal: `openssl rand -hex 32`
- Or any password manager: 64 random letters and digits, no spaces.

Keep it somewhere safe (a password manager). **Never put it in this repository or in a file you commit.**

### 2. Deploy
Click **Deploy to Netlify** above. Netlify copies this repository to your GitHub account, asks for
`CONNECTOR_SECRET` (paste the key from step 1) and builds the site. Wait until it says **Published**.

*Without the button:* fork this repository, then in Netlify choose **Add new project → Import an existing project →
GitHub**, pick your fork, and add `CONNECTOR_SECRET` under **Project configuration → Environment variables**.
Then **Deploys → Trigger deploy**.

### 3. Log in to Picnic (once)
1. Open your site's address (`https://<your-project>.netlify.app`).
2. Paste your secret key.
3. Click **Test verbinding met Picnic** — it should say Picnic is reachable.
4. Enter your Picnic e-mail and password, click **Inloggen**, then enter the SMS code.

Your password is only passed on to Picnic and is **never stored**. Only Picnic's login token is kept, in your own
Netlify project's storage (Netlify Blobs).

### 4. Connect your AI assistant
Your connector address is:

```
https://<your-project>.netlify.app/mcp/<your-secret-key>
```

- **Claude (claude.ai / desktop / mobile):** Settings → Connectors → *Add custom connector* → name `Picnic`,
  paste the address, leave OAuth empty.
- **Other MCP clients** (Claude Code, Cursor, …): add a remote MCP server (Streamable HTTP) with the same address.

Treat this address like a password: anyone who has it can use your cart.

---

## Settings (Netlify → Project configuration → Environment variables)

| Variable | Required | What it is |
|---|---|---|
| `CONNECTOR_SECRET` | yes | Your secret key, at least 32 characters. Shorter keys are refused. |
| `PICNIC_COUNTRY` | no | `NL` (default), `DE` or `FR`. |
| `ALLOWED_IP_PREFIXES` | no | Comma-separated IP prefixes; when set, only those callers are served (extra safety net). |
| `NOTION_TOKEN` | no | Needed for the family menu website and the order-history copy to Notion (see below). |
| `MENU_USERS` | no | Family menu website: first names, comma-separated (no PINs). |
| `MENU_OWNER` | no | Name of the person who may change dishes (default: the first name in `MENU_USERS`). |
| `MENU_RECIPES_PAGE` | no | Notion page with the recipe tables the owner picks dishes from (default: the page titled "Maaltijden"). |
| `MENU_SPELLING` | no | `off` turns off the light spelling fix of reactions (LanguageTool's free public service). |

See [`.env.example`](.env.example). After changing a variable: **Deploys → Trigger deploy**.

## Optional: family menu website

A small website at `https://<your-project>.netlify.app/menu/` where the family sees the weekly menu, reacts to the
proposal (per dish or for the whole menu), rates dishes (1–10 with a comment) and suggests extra standard groceries.
Everyone logs in by tapping their first name — no PIN, no Claude or Notion account needed. Everyone reads everything but can only
change their own feedback; only the owner can change dishes and ingredients (marked "aangepast door …", and Claude never
overwrites them) and approve or reject grocery suggestions. A shared guest login can give 3 ratings per day.

The data lives in Notion, written straight away on every save:

1. Create a page named **Weekmenu** and add your Notion integration to it (••• → *Connections*); set `NOTION_TOKEN`.
2. On first use the site creates three databases there: **Weekmenu-dagen** (one row per day, with a rating and reaction
   column per person), **Weekmenu-weken** and **Weekmenu-boodschappen**. Existing ones are found by title; missing
   columns (e.g. a new family member) are added.

Set `MENU_USERS` (e.g. `Anna,Ben,Cas`) — the first name is the owner unless `MENU_OWNER` says otherwise. There are no PINs: anyone with the link can log in as anyone, the owner included.
Claude reads and writes the menu through the `menu_*` tools of the same connector; `menu_get_updates` lists what the
family changed since Claude last looked.

## Optional: order history in Notion

1. In Notion, create an internal integration (notion.so/profile/integrations → *New integration*), give it
   *Read*, *Update* and *Insert content*, and copy its secret.
2. Create a page named exactly **Picnic-geschiedenis** and add the integration to it (••• → *Connections*).
3. Add the secret as `NOTION_TOKEN` in Netlify and redeploy.

A scheduled function then creates two databases on that page — **Picnic bestellingen** (one row per delivery) and
**Picnic bestelregels** (one row per product per delivery) — copies all completed deliveries once (newest first;
large histories take several hours because Notion allows ~3 changes per second) and afterwards checks every 6 hours for
new deliveries. Progress: button **Voortgang bestelgeschiedenis** on the login page. Payment details are never copied.

Once the history is complete, a second scheduled function keeps **Picnic prijzen <year>** on the same page: one row
per product you ever ordered and one column per week (`Wk 46`) with that week's price, plus current price, last week,
change, lowest/highest this year and the current promotion. It looks up each product once a week (from Monday),
about 1000 products in roughly an hour and a half, and a new database is started each year. Before that, once, it fills the past
from the order history itself: for every year with orders a database **Picnic prijzen <year>** with a column for each
week in which something was bought, holding the price per unit actually paid that week.

---

## Security model

- **Two separate secrets.** `CONNECTOR_SECRET` decides who may talk to your connector; Picnic's login token decides
  what the connector may do at Picnic. Both live only in your Netlify project, never in the code.
- **Wrong or missing key → `404 Not found`.** The connector doesn't reveal that it exists.
- **No ordering or payment tools.** The worst a misbehaving assistant can do is change your cart.
- **Rate limits** on the connector and the login page.
- **Revoking:** *Uitloggen* on the login page invalidates the Picnic token. A new `CONNECTOR_SECRET` (plus redeploy)
  locks out the old connector address.
- **Recommended:** two-factor login on GitHub, Netlify (or the account you log in with) and Picnic.

Found a security problem? See [SECURITY.md](SECURITY.md).

## Updating

Netlify redeploys automatically on every change to your repository's `main` branch.
To get improvements from this repository into your fork: on GitHub, **Sync fork**.

## Netlify credits (Free plan)

The Free plan has 300 credits a month; when they run out, the site pauses until the next month.
Each production deploy costs 15 credits, so bundle code changes. Documentation-only changes don't trigger a deploy
(see `ignore` in `netlify.toml`). The connector itself uses very little: requests and a few seconds of compute.

## Development

```bash
npm install
npm run typecheck
npx netlify-cli dev      # local test at http://localhost:8888 (Blobs are local and empty)
```

## License

[MIT](LICENSE) — uses [picnic-api](https://github.com/MRVDH/picnic-api) (MIT) and the
[MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) (MIT).
