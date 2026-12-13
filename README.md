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
| `img/` | Product and hero photography. `logo.png` is the SnackLab BD badge (header and footer), `mark.png` is the box from it (phone checkout header) and `favicon.png` is the tab icon. The `snack-box-*.jpg` photos are cropped from a phone screenshot, so they are low resolution: replace them with the original files when available. The extra gallery shots (`*-close.jpg`, `*-box.jpg`, `nutri-bar-top.jpg`, `nutri-bar-edge.jpg`, `pouch.jpg`) are crops of the product photos and the hero box photo |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Site sections

The top bar links every section; on phones it opens as a slide-out menu.

- **Home** — hero, a SnackLab BD snack box ad (for students, office workers and everyone at home) with the three sizes, the three snack boxes, a subscribe-and-save panel and delivery/payment notes.
- **Shop** — snacks are sold only inside snack boxes, so the shop lists the three boxes: Small (up to 150 g, ৳199), Medium (up to 250 g, ৳299) and Large (up to 500 g, ৳549).
- **Box pages** (`#product-boxS`, `#product-boxM`, `#product-boxL`) — build your own box. Switch size, then add any of the snacks (Honey Nuts, Mixed Nuts, Honey Granola, Dried Cranberries, Nutri Bar) in 50 g scoops up to the box's weight. The price is the box's price, whatever the mix. Each different mix is its own cart line, and its contents show in the cart, order summary and receipt. Box sizes, weights and the scoop size are in `P` and `SCOOP` in `index.html`.
- **Subscription** — pick snack box sizes, choose every week / 2 weeks / month, pick a first delivery date, address and payment, and see the per-delivery price (10% subscriber saving is sample pricing). Started subscriptions can be skipped, paused, resumed or cancelled from Profile.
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

## Nutrition in your order (order confirmation)

After an order is placed, by cash on delivery or demo card, the confirmation page shows **Nutrition in your order** directly below the receipt. There is one entry per product bought. Two packs of one snack still give one entry, and figures are always per serving. Each entry shows the pack size (as a separate pill), the serving size, and protein, fibre, carbohydrates, fat and energy. It also gives a "Why this snack?" line, a "Portion tip", an allergen note and a source line. The section is built from the saved order, so it still works after checkout empties the cart.

- Data lives in `NUTRITION` in `index.html`, one entry per product id. Use `perServing` for values from a real pack label, or `per100` for a reference food, which gets scaled to `serving` grams. Only the values given are shown. A product with none shows "Nutrition details for this product are coming soon." To add a new product (for example dates), add it to `P` and give it a `NUTRITION` entry.
- SnackLab packs have no printed nutrition label yet. Mixed Nuts and Dried Cranberries therefore use USDA FoodData Central reference foods (#170588 and #171723), quoted per 100 g and scaled to US FDA reference servings (21 CFR 101.12: nuts 30 g, dried fruit 40 g). The source line says so. Swap in the label values when labels exist.
- Orders now contain snack boxes, and boxes show "coming soon" because no nutrition source covers a mixed box yet. The sourced values for Mixed Nuts and Dried Cranberries stay in `NUTRITION` for when box nutrition is worked out from the contents.
- Allergen notes come from each product's listed ingredients. Check them against the real pack labels.
- Nothing is labelled "Doctor's recommendation", because no doctor has reviewed the text.

## Behaviour worth knowing

- Cart math: subtotal = Σ quantity × price, flat ৳60 delivery, total = subtotal + delivery. Quantities cap at 99.
- Address fields validate on blur once filled and all together on Continue; the error summary lists what needs attention.
- The cart clears only when an order is placed.
- Pages are addressable by hash: `#home`, `#shop`, `#shop-nuts`, `#product-nuts`, `#subscription`, `#about`, `#contact`, `#profile`, `#address`, `#payment`, `#review`, `#confirmation`.

## Demo only

This is a design prototype. No orders are placed, no payments are taken, and only the test card number is accepted. The sample address, the test card details and the pack sizes (200 g, 250 g, 100 g, 4 bars) are placeholders.

## Run locally

Open `index.html` through any static server, for example:

```sh
python3 -m http.server 8000
```

then visit http://localhost:8000.
