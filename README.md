# SnackLab — shop and checkout prototype

A clickable prototype of SnackLab, a Bangladeshi snack store, from the shop shelf through checkout to order confirmation. Both checkout paths work end to end:

- **Shop with a demo card** — add snacks, use the sample address, add the test card `4242 4242 4242 4242`, pay ৳740.
- **Shop with cash on delivery** — same path, pick Cash on delivery, place the order and see "৳740 due on delivery".

**Live site:** https://mrrajamiaraj.github.io/snack_lab/

**Figma file** (Foundations, Components, Desktop 1440, Mobile 390, wired prototype flows): https://www.figma.com/design/QYoDqBqeRwhU7Xga0HIwD1

## What's in here

| Path | What it is |
| --- | --- |
| `index.html` | The whole prototype: markup, styles and script in one file, no build step |
| `img/` | Product and hero photography, logo and mark (SVG) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Site sections

The top bar links every section; on phones it opens as a slide-out menu.

- **Home** — hero, a Honey Nuts feature (new in the shop), shop-by-category tiles, the other four snacks, a subscribe-and-save panel and delivery/payment notes.
- **Shop** (dropdown: All snacks, Nuts & seeds, Granola, Dried fruit, Bars) — the full catalogue with category filters and price sorting. Each category has its own link, e.g. `#shop-granola`.
- **Subscription** — build a box, choose every week / 2 weeks / month, pick a first delivery date, address and payment, and see the per-delivery price (10% subscriber saving is sample pricing). Started subscriptions can be skipped, paused, resumed or cancelled from Profile.
- **About** — brand story, what's in each pouch and what SnackLab cares about (sample copy).
- **Contact** — a validated message form with topics, sample contact details and quick answers. Nothing is sent.

## Demo profile

Open **Profile** in the header to try account features without an account:

- **Personal details** — name, mobile and email; checkout uses them to start new addresses.
- **Saved addresses** — add, edit, label (Home, Work, Other), set a default, remove. Checkout offers them as one-tap choices, and a new address can be saved from checkout.
- **Demo cards** — test numbers only (4242 4242 4242 4242 or 5555 5555 5555 4444). Only the last four digits are kept. Pick a saved card at payment, or save a new one from checkout.
- **Subscriptions** — boxes started on the Subscription page: skip the next delivery, pause, resume or cancel.
- **Orders** — every order placed in this visit, with its receipt.

Nothing is stored: no cookies, no localStorage, no server. Refreshing the page clears the cart, profile, subscriptions, orders and messages.

## Behaviour worth knowing

- Cart math: subtotal = Σ quantity × price, flat ৳60 delivery, total = subtotal + delivery. Quantities cap at 99.
- Address fields validate on blur once filled and all together on Continue; the error summary lists what needs attention.
- The cart clears only when an order is placed.
- Pages are addressable by hash: `#home`, `#shop`, `#shop-nuts`, `#subscription`, `#about`, `#contact`, `#profile`, `#address`, `#payment`, `#review`, `#confirmation`.

## Demo only

This is a design prototype. No orders are placed, no payments are taken, and only the test card number is accepted. The sample address, the test card details and the pack sizes (200 g, 250 g, 100 g, 4 bars) are placeholders.

## Run locally

Open `index.html` through any static server, for example:

```sh
python3 -m http.server 8000
```

then visit http://localhost:8000.
