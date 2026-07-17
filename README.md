# Diyama Quote Builder

A polished, fully client-side quotation and estimate generator by Diyama Solutions. Intended for the subdomain **quote.diyama.online**.

## What it does

- Split editor and live quotation preview (stacks on mobile).
- Your business details (name, address, phone, email, initials or emoji avatar).
- Client "bill to" details (name, address, email).
- Auto-suggested but editable quote number, issue date, and an emphasized "valid until" date.
- Line items (description, quantity, unit price, auto line total; add and remove).
- Currency shown in Zambian Kwacha as "K" (e.g. K1,250.00): subtotal, optional tax %, grand total.
- Terms and notes, plus a clear "This quotation is valid until <date>" line on the document.
- One-click branded PDF export via jsPDF and jsPDF-AutoTable.
- Saved quotations in localStorage: reopen, duplicate, delete, and start a New Quote. Everything persists.
- Link to the companion invoicing tool at invoice.diyama.online.

## Running it

No build step. Just open `index.html` in any modern browser, or host it on a static server / the `quote.diyama.online` subdomain. It needs an internet connection the first time to load Google Fonts and the jsPDF CDN scripts.

## Tech

- Single self-contained `index.html` (inline CSS and JS).
- Fonts: Playfair Display (headings and wordmark) and DM Sans (body/UI).
- PDF: jsPDF 2.5.1 + jsPDF-AutoTable 3.8.2 (loaded from CDN).
- Data is stored only in the visitor's browser via `localStorage`. No backend, no tracking.

## Notes

- Follows the shared Diyama app design system (teal/gold palette, warm surface, sticky translucent header, branded footer).
- No em dash characters are used in any visible UI text, per brand rules.
