# NusaSlice — Craft Your Slice

A pizza ordering web app that blends Indonesian (Nusantara), Italian and Taiwanese flavours. Built as a Human–Computer Interaction (HCI) prototype with a mobile-first layout.

> Note: this is a front-end prototype. Orders, payments and tracking are not actually processed.

## Features

- A menu of 12 pizzas with filters for cuisine origin and vegetarian options
- Pizza Atelier: a 5-step builder (dough, sauce, whole or half-and-half, toppings, spice level)
- Toppings grouped into proteins, cheeses, vegetables & herbs, and sauces & extras
- Line-icon badges for diet, spice and allergens (illustrative data)
- Three sizes with people icons: 9” (1 person), 12” (2–3), 14” (3–4)
- Topping rules: up to five per side, and sweet boba cannot share a side with savoury proteins
- Cart, checkout (pickup or delivery) and order tracking
- Payment options for Taiwan, Indonesia and international users
- Three languages: English, Bahasa Indonesia and 繁體中文

## Design principles

Based on *Universal Principles of Design* (Lidwell, Holden & Butler).

| Principle | How NusaSlice applies it |
|---|---|
| Hick’s Law | Menu filters and a 5-step builder limit the choices shown at once |
| Chunking | Menu categories and grouped toppings |
| Progressive Disclosure | Pizza Atelier appears only when the user chooses to customize |
| Fitts’s Law | Large buttons near the bottom; toppings work by tap or drag |
| Constraints | Topping limit and blocked combinations |
| Confirmation | Recipe summary and order confirmation |
| Aesthetic-Usability Effect | Consistent Nusantara artisan look with pizza photography |
| Visibility of System Status | Live preview and price, plus order tracker |
| Iconic Representation | Icons for ingredients, diet, allergens and portion size |
| Mental Model | Start from a familiar recipe, then build it like a real pizza |

## Menu

| Origin | Pizza | Base price (Medium) |
|---|---|---|
| Nusantara | Minang Rendang | NT$420 |
| Nusantara | Cakalang Matah | NT$390 |
| Nusantara | Sate Ayam | NT$390 |
| Nusantara | Rendang Jamur | NT$360 |
| Nusantara | Tempe Balado | NT$350 |
| Italian | Classic Margherita | NT$320 |
| Italian | Quattro Formaggi | NT$380 |
| Italian | Diavola | NT$400 |
| Italian | Funghi | NT$370 |
| Taiwanese | Century Egg & Pig’s Blood Cake (contains pork) | NT$420 |
| Taiwanese | Stinky Tofu Taiwan Chicken | NT$410 |
| Taiwanese | Boba Milk Tea Pizza | NT$380 |

## Tech stack

Plain HTML, CSS and JavaScript in a single file, with no framework and no build step. Images are embedded in the file. Fonts (DM Sans and Playfair Display) are loaded from Google Fonts.

## Getting started

1. Clone or download this repository.
2. Open `NusaSlice__Craft_Your_Slice.html` in your browser.

No installation is required.

## Deploying to GitHub Pages

1. Rename the HTML file to `index.html`.
2. Go to **Settings → Pages** in your repository.
3. Select **Deploy from a branch**, then the `main` branch and the `/ (root)` folder.

## AI disclosure

- Claude (Anthropic) was used to help write and revise the code and this README.
- The Taiwanese and Italian pizza photos (except Margherita) were generated with Gemini.
