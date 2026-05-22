# The Crêpe Van — Website

A clean, fast, single-page static website for **The Crêpe Van** — loaded crêpes,
Belgian waffles and thick milkshakes, with locations in Randpark Ridge (Joburg)
and Moreleta Park (Pretoria).

Pure HTML / CSS / JavaScript — no build step, no dependencies. Upload and go.

## Files

```
index.html               The whole site (one page)
styles.css               All styling
script.js                Nav, menu tabs, scroll animations, franchise form
The-Crepe-Van-Menu.pdf   Downloadable menu (linked from the Menu section)
images/                  Logo, food photos and location photos
```

## How to host on Hostinger

1. Log in to Hostinger → **hPanel** → your hosting plan.
2. Open **File Manager** and go into the `public_html` folder.
3. Upload **everything in this folder** — `index.html`, `styles.css`,
   `script.js`, `The-Crepe-Van-Menu.pdf` and the entire `images/` folder.
   (Keep the folder structure exactly as-is.)
4. Visit your domain — the site is live.

> Tip: zip this folder, upload the single zip in File Manager, then use
> "Extract" — it's faster than uploading files one by one.

## Things to update before going live

A few links are placeholders — swap in the real ones:

| Where | What to change |
|-------|----------------|
| `index.html` — Order Online section | Replace the Uber Eats and Mr D links (`https://www.ubereats.com/za` and `https://www.mrdfood.com`) with the exact store pages for The Crêpe Van. |

The Franchise section's "Email Us About Franchising" button opens the
visitor's email app addressed to `info@thecrepevan.co.za` — no setup needed.

Everything else — menu items, prices, addresses, phone numbers, hours and
social links — is pulled straight from the current Crêpe Van menu and site.

## Editing content

- **Menu items / prices** — edit directly in `index.html` inside the
  `menu-panel` sections. Each item is one `<article class="m-item">`.
- **Colours / fonts** — change the variables at the top of `styles.css`
  (`:root` block). Brand red is `#eb1c24`.
- **Photos** — replace files in `images/` (keep the same filenames), or add
  new ones and update the `src` paths.

## Notes

- Works on all modern browsers and degrades gracefully without JavaScript.
- Fully responsive — tested at desktop and mobile widths.
- Fonts (Fraunces + Hanken Grotesk) load from Google Fonts, so the site
  needs an internet connection to show its display type.
