# Nest Purge Hygiene Services — Invoicing

A single-page invoicing app for Nest Purge Hygiene Services. No server, no database, no build
step — one HTML file plus icons. Invoices are stored in the browser that created them.

**Live app:** https://josephmumba93-prog.github.io/nest-purge-invoicing/

## What it does

- **New invoice** — client name and phone (email and site address optional), invoice date,
  optional due date, and as many lines as you need.
- **Services or products per line** — a service line gives you the eight Nest Purge service
  types in a dropdown and a description box that pre-fills a standard scope you can edit;
  a product line is free text. Quantity × unit price in Kwacha, totals calculated as you type.
- **Automatic invoice numbers** — built from the invoice date, so 1 December 2026 gives
  `NPHS-261201`. A second invoice on the same day becomes `NPHS-261201-2`. Change the date and
  the number follows, unless you type your own. The prefix is editable in Settings.
- **Terms and instructions** — optional, pre-filled from your default in Settings.
- **All invoices** — search by number, client, phone or service; open or delete any invoice.
- **Dashboard** — total invoiced, the current month, number of invoices, average invoice, a
  monthly trend chart and your most recent invoices.
- **Print / save as PDF** — a clean A4 sheet with the logo, your company details, a horizontal
  "Nest Purge Hygiene Services" watermark and signature lines. Use your browser's print dialog
  and choose *Save as PDF*.
- **Works on phones** — and offline, once it has been opened at least once.

## Putting it on GitHub Pages

1. On GitHub, click **New repository**. Name it `nest-purge-invoicing`, set it to **Public**,
   and create it.
2. On the empty repository page, click **uploading an existing file**.
3. Drag in every file from this folder: `index.html`, `manifest.webmanifest`, `sw.js`,
   `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.png` and this `README.md`.
   Click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to
   *Deploy from a branch*, **Branch** to `main` and the folder to `/ (root)`. Click **Save**.
5. Wait a minute, then open
   `https://<your-username>.github.io/nest-purge-invoicing/`.

The files must sit at the top level of the repository, not inside a sub-folder, or the icons
and offline support will not load.

## Installing it on a phone

Open the link in Chrome (Android) or Safari (iPhone), then:

- **Android:** menu → *Add to Home screen* / *Install app*
- **iPhone:** Share → *Add to Home Screen*

It then opens full-screen with the Nest Purge shield as its icon, and keeps working with no
signal.

## How data is stored

Everything is kept in the browser's local storage on the device that created it.

- Invoices save automatically as you create and edit them.
- They stay on that device and browser. Nothing syncs between a phone and a laptop, and each
  person using the app has their own separate set of invoices.
- Clearing browsing data, "clear site data", or uninstalling the browser erases them.

Because of that, **Settings → Backup** lets you download a `.json` backup (or copy it to the
clipboard) and paste it back to restore. Do this now and then, and before clearing anything.
Restoring replaces invoices whose number matches and adds the rest.

## Updating the app later

Upload the new `index.html` over the old one, then open `sw.js` in GitHub, click the pencil
icon and change `nphs-invoicing-v1` to `nphs-invoicing-v2` (any new value). That tells phones
already carrying the old copy to fetch the new one. Your saved invoices are untouched.

## Notes

- Storage keys are prefixed `nphs.`, so this app and the Gersh invoicing app can live on the
  same `github.io` account without touching each other's data.
- There is no VAT or withholding-tax line. If Nest Purge registers for VAT, that needs adding.
- The invoice layout is in `index.html` — everything between `function docHtml(` and the
  closing brace of that function.
