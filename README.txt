UEL Power website (plain HTML/CSS) - 18 Dec 2026

Files
  index.html                  Home
  products/index.html         /products/  (UPS & Batteries)
  solar/index.html            /solar/
  amc/index.html              /amc/
  about/index.html            /about/
  contact/index.html          /contact/
  privacy-policy/index.html   /privacy-policy/  (same URL as the live page given to Meta)
  assets/style.css            all styling (colours from the UEL logo)
  assets/uel-logo.jpg         UEL logo

Header, footer and contact details are repeated in every page. If the phone or email
changes, search-and-replace across all six index.html files.

Items to confirm with UEL are marked in the HTML as  <!-- CONFIRM with UEL: ... -->
(start year, models/ratings, battery brands, AMC price per battery / GST,).
The page text reads fine without them.

The contact form has no server code: it opens WhatsApp with the customer's message to 98432 07180.

Upload (Hostinger hPanel, needs a Web Hosting plan, not only the Website Builder):
  1. Back up: keep the builder site as is until the new one is checked.
  2. hPanel -> Websites -> uelpower.co.in -> File Manager -> public_html.
  3. Upload everything in this folder (keep the folder structure), including assets/uel-logo.jpg.
  4. Open https://uelpower.co.in/ and every page; test Call, WhatsApp and the form on a phone.
Do not change the footer's legal line (name, GST address, GSTIN): Meta verification uses it.
