# SnackLab

A clickable prototype of a Bangladeshi snack shop. Fill a box with any mix of snacks, pay one price for the box, and go through checkout to a receipt.

**[Open the live site](https://mrrajamiaraj.github.io/snack_lab/)**

![SnackLab home page: a gift box of cashews, granola and cranberries beside the words "Snack smart. Live better."](docs/home.jpg)

It is a design prototype. No order is placed, no payment is taken, and refreshing the page clears everything.

## What works

- **Build a box:** choose Small, Medium or Large, then add snacks in 50 g scoops until it is full
- **Checkout:** cash on delivery or a test card, with address checks and a receipt at the end
- **Subscription:** choose a box, how often and a first date, then skip, pause or cancel it later
- **Profile:** saved addresses, demo cards and past orders for the visit
- **Phones:** a slide-out menu and layouts for small screens

## Where the code is

| Branch | Holds |
|---|---|
| [`gh-pages`](https://github.com/mrrajamiaraj/snack_lab/tree/gh-pages) | The whole site: one `index.html` with no build step, and the photos. Its [README](https://github.com/mrrajamiaraj/snack_lab/blob/gh-pages/README.md) explains every screen and how to change prices and products |
| `main` | This page |

## Run it

```bash
git clone --branch gh-pages https://github.com/mrrajamiaraj/snack_lab.git
cd snack_lab
python3 -m http.server 8000
```

Then open <http://localhost:8000>.
