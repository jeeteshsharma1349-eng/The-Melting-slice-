# Zaika Food Junction Billing

Premium, responsive offline-first billing web app/PWA. Includes manual item/price/quantity entry, quick menu, discount, totals, saved bills, CSV export, receipt preview, 58/80mm print selection, and install-to-home-screen support.

## Shop details prefilled
- Zaika Food Junction
- VPO Dhatrath, Jind, Haryana
- 8307717334 / 7027213580

## Publish on GitHub Pages (needed for install prompt)
1. Create a GitHub repository named `zaika-billing`.
2. Upload all four files from this folder to repository root.
3. In repository Settings → Pages, choose Deploy from a branch, `main`, `/root`, Save.
4. Wait for the Pages URL. Open it in Chrome on Android, menu ⋮ → Install app / Add to Home screen.
5. For thermal printing, pair/connect your printer and use Android print service or compatible Bluetooth printer app. Browser print compatibility varies by printer.

You can also open `index.html` for testing, but PWA installation and offline service-worker features require HTTPS (GitHub Pages provides it).

## Data
Bills and settings are stored in browser localStorage on this device. They do not automatically sync across phones. Export bills CSV for backup.
