# Bracelle — Handmade Beaded Bracelet Showcase Website

A complete, ready-to-deploy website for a handmade beaded bracelet brand. Plain HTML, CSS and vanilla JavaScript — no build step, no dependencies to install.

## What's included

```
bracelle-website/
├── index.html            Home page (hero, bestsellers, collections, trust strip)
├── shop.html              Full catalog with live search, filters and sorting
├── product.html           Product detail page (reads ?id= from the URL)
├── about.html              Brand story, values, founder note
├── custom-orders.html     Custom bracelet request form
├── contact.html            Contact form + studio info
├── wishlist.html          Saved items (persisted in the browser)
├── checkout.html          Demo checkout with order summary + confirmation
├── account.html           Sign in / create account (front-end demo)
├── css/
│   └── style.css          All styles (design tokens live at the top as CSS variables)
├── js/
│   ├── products.js        Product data — the single source of truth
│   ├── cart.js             Cart + wishlist logic (persisted to localStorage)
│   └── main.js              Navigation, search, filters, form validation
├── images/
│   └── products/           One SVG illustration per bracelet
└── README.md
```

## How to preview it

You don't need to install anything. Pick one:

- **Easiest:** double-click `index.html` to open it directly in your browser.
- **Recommended (avoids browser file-access quirks):** run a tiny local server from inside the `bracelle-website` folder:
  ```
  python3 -m http.server 8000
  ```
  then open `http://localhost:8000` in your browser.
- **Deploy anywhere:** upload the whole `bracelle-website` folder as-is to Netlify, Vercel, GitHub Pages, or any static web host. There is nothing to build or compile.

## How everything works

- **Cart & wishlist** are stored in the browser's `localStorage`, so they persist across page reloads and browser restarts (per browser/device — there's no backend or database).
- **Search** (both the header search icon and the Shop page search bar) filters products live as you type, matching name, category, or color.
- **Filters & sorting** on the Shop page combine category, color, sale/new status, a search term, and a sort order — all client-side, no page reloads.
- **Checkout** is a front-end demo: it validates the form, shows an order summary pulled from your cart, and displays a confirmation screen. No real payment is processed and no data leaves the browser.
- **Forms** (contact, custom orders, checkout, newsletter, sign in/up) all have inline validation with helpful error messages.

## How to add a new bracelet

Everything renders from one file: `js/products.js`. To add a new product, add a new object to the `PRODUCTS` array:

```js
{
  id: "your-new-bracelet",              // must be unique, used in the URL (?id=)
  name: "Your New Bracelet",
  price: 12.99,
  salePrice: null,                       // set to the original price if this item is on sale
  category: "Charm",                     // Charm | Pearl | Gemstone | Minimalist | Gift Sets
  color: "Pink",                         // used by the color filter
  badge: "New",                          // "New" | "Best Seller" | "Sale" | ""
  image: "images/products/your-new-bracelet.svg",
  description: "A short, on-brand description.",
  details: ["Bullet point one", "Bullet point two"]
}
```

It will automatically appear on the Shop page, in search results, and be reachable at `product.html?id=your-new-bracelet`. To feature it on the home page, add its `id` to the `bestsellerIds` or `collectionIds` array near the bottom of `index.html`.

## Swapping in real product photography

The images in `images/products/` are custom-generated SVG illustrations designed to match each bracelet's color story — they keep the site fully working and visually cohesive without needing real photography. When you have real product photos:

1. Save the new photo (JPG or PNG recommended, square aspect ratio, consistent soft lighting) into `images/products/`.
2. Update that product's `image` path in `js/products.js` to point to the new file.

No other code changes are needed — every page reads the image path from that one file.

## Design tokens

All colors, fonts and radii are defined as CSS variables at the top of `css/style.css`, so the whole site can be re-themed by editing one place:

```css
:root{
  --bg-color:#FFFDF8;
  --accent-primary:#FFD6E7;
  --accent-secondary:#DCCBFF;
  --highlight:#CFEFFF;
  --btn-color:#FFB6D9;
  --btn-hover:#F99CC8;
  --heading-color:#4A4A4A;
  --body-text:#6B6B6B;
  ...
}
```

Fonts used: **Playball** (script logo), **Fraunces** (headings), **Poppins** (body) — all loaded from Google Fonts via a single `@import` at the top of `style.css`.

## Browser support

Built and tested for current versions of Chrome, Safari, Firefox and Edge, with full responsive layouts down to mobile widths (~360px).
