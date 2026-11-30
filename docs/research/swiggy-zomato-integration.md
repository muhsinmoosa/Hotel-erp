# Swiggy & Zomato integration: initial research

_Researched: 30 Nov 2026. Endpoint names and onboarding rules change often, so check them against the official portals before building._

## TL;DR

1. **No public self-serve API.** Neither Swiggy nor Zomato lets a single restaurant sign up for an API key. Order and menu APIs are given only to **approved POS / technology partners**.
2. **Zomato** has an official POS Developer Platform (launched Sep 2024) with docs for menus, stock and the live order flow. You sign up as a POS vendor and get approved.
3. **Swiggy** has no public API documentation. Access comes through Swiggy's POS partnership team. Vendors report a high bar and a long timeline.
4. **Recommended first step:** integrate through a **middleware aggregator** (UrbanPiper, or similar such as Deliverect or Restrologic). You build one API integration and they handle Swiggy, Zomato and others. You can switch to direct integrations later if volume justifies it.

## What the APIs can do

| Capability | Zomato (direct) | Swiggy (direct) | Via UrbanPiper |
|---|---|---|---|
| Push or update the full menu (items, prices, variants, add-ons) | Yes, `POST /online-ordering/v3/menu/add` | Yes (menu-sync API, partners only) | Yes, catalogue ingestion |
| Mark an item in or out of stock | Yes, `/online-ordering/v3/menu/item/stock` | Yes | Yes, item actions and stock-out |
| Receive new orders | Yes, Order Relay **webhook** to your server | Yes, webhook to POS | Yes, single order webhook |
| Accept or reject, mark ready, update order status | Yes | Yes | Yes, order status API |
| Rider assignment and status updates | Yes, rider-assignment webhook | Yes | Yes |
| Open or close the store | Yes | Yes | Yes, store actions (`platform: swiggy / zomato`) |
| Sandbox / test orders | Yes, developer platform | Ask partner team | Yes, Atlas "Developer Tools" can simulate Swiggy and Zomato orders |

Watch out: on Zomato, **each menu-add call briefly takes the restaurant out of search**, so batch menu changes into one request. Don't send one request per edit.

## Integration options

### Option A: through an aggregator (recommended to start)
- **How:** Sign up with UrbanPiper (Atlas dashboard), get an API key under *Settings → API Access*, then implement their catalogue, order, and store APIs plus their webhooks.
- **Docs:** https://api-docs.urbanpiper.com and https://api-ordering-docs.urbanpiper.com
- **Pros:** one integration covers Swiggy, Zomato, Zomato/Swiggy Market and others. Sandbox available. Weeks of work instead of months.
- **Cons:** monthly or per-outlet fees. Another dependency. The restaurant still needs active Swiggy and Zomato merchant accounts.

### Option B: direct Zomato integration
- **How:** Register on Zomato's POS Developer Platform, build against their docs, pass certification, go live per outlet.
- **Docs:** https://www.zomato.com/developer/integration/docs/
- **Pros:** no middleman fee; full feature access.
- **Cons:** you must be accepted as a POS vendor. You also need to pass certification and maintain the integration yourself.

### Option C: direct Swiggy integration
- **How:** Contact Swiggy's POS or partner-integration team through the Swiggy Partner portal. Documentation is shared only after you are accepted.
- **Cons:** opaque requirements. Vendors cite several quarters to get approved. Practical only once you have many outlets.

**Avoid** scraping, or third-party "unofficial" Swiggy/Zomato APIs. They break the platforms' terms and can get the restaurant delisted.

## UrbanPiper pricing (as of Nov 2026)
UrbanPiper publishes **no public pricing**. Every customer gets a custom quote based on outlet count, modules and order volume. Third-party estimates (unverified, and they disagree):
- Integration hub (Swiggy/Zomato): about **₹800–₹2,500 per outlet per month** in one comparison, and **₹3,500–₹6,500 per outlet per month** in another.
- Meraki (own ordering website): about ₹4,500 per month, or ₹9,000 per month with apps (2022 figure, likely outdated).
- Ask also whether API access for a third-party POS/ERP like ours is priced separately from their restaurant plans.

## Prerequisites for the restaurant (any option)
- Active Swiggy and Zomato merchant listings: FSSAI licence, GST, PAN, bank account. Expect about 1–2 weeks of verification per platform.
- A public HTTPS endpoint for webhooks, with signature or auth verification.
- A stable internal ID for every menu item, mapped to each platform's item ID.

## How this fits the ERP

```
             ┌───────────── Hotel ERP ─────────────┐
 Dashboard → │ Menu Items ─┬─ Recipes (BOM) ─ Raw Material Stock
             │             │                        │
             │   Channel Sync Service  ◄────────────┘ (auto out-of-stock)
             │   ├─ ChannelAdapter interface        │
             │   │   ├─ UrbanPiperAdapter (phase 1) │
             │   │   ├─ ZomatoAdapter (later)       │
             │   │   └─ SwiggyAdapter (later)       │
             │   └─ Webhook receiver → Orders → KOT → deduct stock
             └─────────────────────────────────────┘
```

Key design points:
1. **`ChannelAdapter` interface** with methods like `pushMenu`, `setItemStock`, `setStoreStatus`, `updateOrderStatus` and `parseWebhook`. Start with one implementation (an aggregator) and add direct adapters later without touching core code.
2. **Mapping tables:** `channel_item_map(menu_item_id, channel, external_id)` and the same for outlets, categories and add-ons.
3. **Recipe-driven availability.** This is the ERP's advantage. When an order deducts raw materials and an ingredient drops below what a dish needs, the ERP automatically marks that dish out of stock on every channel.
4. **Inbound orders** land in one `orders` table with a `channel` field. They follow the same flow as dine-in orders (KOT, then preparation, then stock deduction), and status updates are sent back to the channel.
5. **Reliability:** idempotent webhook handling (dedupe on the external order ID), a retry queue for outbound calls, an audit log of every payload, and batched menu pushes because of the Zomato search caveat above.

## Suggested next steps
1. Confirm the restaurant(s) are already live on Swiggy and Zomato.
2. Request a demo or sandbox from UrbanPiper (and one alternative) to compare pricing per outlet.
3. Register on Zomato's POS Developer Platform in parallel. The docs are useful for data modelling even if you start with an aggregator.
4. Scaffold the ERP core (menu, recipes, raw materials, stock) with the channel-mapping tables and the `ChannelAdapter` interface from day one.

## Sources
- Zomato POS integration docs: https://www.zomato.com/developer/integration/docs/api-documentation/menu-management/
- Zomato add-menu flow: https://www.zomato.com/developer/integration/docs/getting-started/development-for-integration/menu-integration-flow/add-menu/
- Zomato live order flow: https://www.zomato.com/developer/integration/docs/getting-started/development-for-integration/live-order-flow/restaurant-confirms-order/zomato-logistics/
- Zomato POS developer platform launch: https://ts.yourstory.com/2024/09/zomato-pos-developer-platform-streamlined-faster-integrations
- Swiggy third-party order platform (engineering write-up): https://asadabrar.substack.com/p/2-building-the-3rd-party-order-management
- Integration options overview (vendor blog): https://restrologic.com/blog/swiggy-zomato-api-integration-options
- UrbanPiper developer tools: https://api-docs.urbanpiper.com/downstream/getting-started/developer-tools
- UrbanPiper store actions: https://urbanpiper.helpjuice.com/55452-faqs/store-actions-api
- Odoo + UrbanPiper setup: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/restaurant/urban_piper.html
- UrbanPiper pricing estimates: https://servyn.in/vs/urbanpiper/, https://swadeshiapps.com/business/urbanpiper, https://yourstory.com/2022/06/bengaluru-b2b-startup-urbanpiper-zomato-swiggy
- Zomato PHP SDK (community): https://packagist.org/packages/tims/zomato-pos-php-sdk
