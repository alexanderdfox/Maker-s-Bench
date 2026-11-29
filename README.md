# Handmade Shop — Customization Guide

This project is a single-file, zero-dependency storefront (`index.html`) powered by a `SHOP_CONFIG` object[cite: 1]. Everything you need to customize—branding, colors, categories, products, and checkout behavior—lives inside the `<script>` section at the bottom of the file[cite: 1].

---

## Quick Start

1. Open the HTML file in your editor and locate `const SHOP_CONFIG = { ... }`[cite: 1].
2. Edit the fields described below and save the file[cite: 1].
3. Open the file in any web browser (or host it on GitHub Pages, Netlify, Vercel, or any static web host) to preview your changes.

---

## Customizing `SHOP_CONFIG`

### 1. Store Identity & Checkout Defaults

| Property | Type | Description & Example |
| :--- | :--- | :--- |
| `name` | `string` | Your shop's display name (used in the header, browser tab, and order email body). Example: `"Maker's Bench"`[cite: 1] |
| `tagline` | `string` | Short subtitle shown under your shop name in the header. Example: `"Independent craftspeople · No algorithms, no AI"`[cite: 1] |
| `currency` | `string` | Currency symbol prepended to formatted prices. Example: `"$"`, `"€"`, `"£"`[cite: 1] |
| `orderEmail` | `string` | Fallback email address used when checking out via `mailto:` (when a single item with a `checkoutUrl` isn't being checked out). Example: `"orders@example.com"`[cite: 1] |

---

### 2. Colors & Theme (`theme`)

The `theme` object sets CSS custom properties (`--bg`, `--surface`, `--text`, `--muted`, `--accent`, `--accent-text`, `--border`) on `document.documentElement` when the page loads[cite: 1]. Use any valid CSS color value (hex, `rgb()`, etc.):

```js
theme: {
  bg: "#faf7f2",         // Main page background
  surface: "#ffffff",    // Header, cards, inputs, and cart drawer background
  text: "#221f1d",       // Primary body and heading text
  muted: "#665f59",      // Secondary text (makers, descriptions, subtitles)
  accent: "#9c4a27",     // Active filter buttons, primary buttons, and checkout CTA
  accentText: "#ffffff", // Text color on top of accent buttons
  border: "#e5ddd3"      // Card, header, input, and divider borders
}
```[cite: 1]

> **Tip:** You can also adjust `--radius` (default `8px`) or fonts/spacing in the `<style>` block at the top of the file[cite: 1].

---

### 3. Category Filters (`categories`)

Each item in `categories` renders a filter button above the product grid[cite: 1]:

```js
categories: [
  { id: "all", label: "All Goods" },
  { id: "ceramics", label: "Ceramics" },
  { id: "textiles", label: "Textiles" }
]
```[cite: 1]

* Keep `{ id: "all", label: "All Goods" }` (or rename its `label`) so shoppers can view the full catalog[cite: 1].
* Make sure every product's `category` matches the `id` of one of your category entries[cite: 1].

---

### 4. Products (`products`)

Add, edit, or remove objects inside the `products` array[cite: 1]:

```js
{
  id: "mug-01",
  title: "Speckled Stoneware Mug",
  maker: "Clara Studio",
  category: "ceramics",
  price: 28.00,
  badge: "Small Batch",
  description: "12 oz wheel-thrown mug with raw iron-flecked clay base.",
  image: "[https://images.unsplash.com/photo-1514228742587-6b1558fcca3d?auto=format&fit=crop&w=800&q=80](https://images.unsplash.com/photo-1514228742587-6b1558fcca3d?auto=format&fit=crop&w=800&q=80)",
  checkoutUrl: ""
}
```[cite: 1]

* **`id`** (`string`): Unique identifier for each product (also used to store cart quantities in `localStorage`)[cite: 1].
* **`title`** (`string`): Product name shown on the card and cart[cite: 1].
* **`maker`** (`string`): Creator or studio name; searchable in the search bar[cite: 1].
* **`category`** (`string`): Must match a category `id` from `SHOP_CONFIG.categories`[cite: 1].
* **`price`** (`number`): Numeric price (formatted automatically to two decimal places with `SHOP_CONFIG.currency`)[cite: 1].
* **`badge`** (`string`): Optional corner pill label (e.g., `"Small Batch"`, `"Signed Edition"`, `"One of a Kind"`). Leave as `""` to hide[cite: 1].
* **`description`** (`string`): Short product summary; also searchable in the search bar[cite: 1].
* **`image`** (`string`): Image URL or relative path (e.g., `./images/mug.jpg`). If left empty or if the image fails to load, the product title is shown as a fallback[cite: 1].
* **`checkoutUrl`** (`string`): Optional direct payment link (such as a Stripe Payment Link or PayPal URL)[cite: 1].

---

## How Checkout Works

When a shopper clicks **Proceed to Checkout**[cite: 1]:

1. **Direct Payment Link (Single Item):** If the cart contains **only 1 item** (regardless of quantity) and that product has a non-empty `checkoutUrl`, it opens `checkoutUrl` in a new tab[cite: 1].
2. **Order Summary Email (Fallback):** For multi-item carts—or when `checkoutUrl` is blank—it opens the shopper's mail client via a `mailto:` link addressed to `SHOP_CONFIG.orderEmail` containing a plain-text list of items, quantities, and the total[cite: 1].

---

## Storage & Resetting Cart Data

* Cart contents are saved in the browser under the `localStorage` key `"open_shop_cart"`[cite: 1].
* If you change a product's `id` and want to clear stale test items from your browser, run `localStorage.removeItem("open_shop_cart")` in your browser's DevTools console and refresh[cite: 1].
