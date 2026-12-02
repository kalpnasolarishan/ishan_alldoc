# Kalpna Docs - browser version (nothing stored)

Open index.html from a web address (it will not work by double-clicking the file; the browser blocks it). Everything runs on the
visitor's device: the customer's details, signature and e-stamp photo are never sent anywhere and never saved.

## Put it online
Upload these to a new repository (or any static host): index.html, app.js, pdf-lib.min.js, rupee.js and the assets folder.
- GitHub Pages: repository > Settings > Pages > Deploy from a branch > main > / (root). The site appears at https://<you>.github.io/<repo>/
- Cloudflare Pages or Netlify: create a project, upload the same folder. (GitHub's rules do not allow its free Pages for a business
  running software as a service, so use one of these if you will sell or rent it. Check each host's current terms.)

## Do NOT put these in the repository (a public site shows every file to everyone)
Your seal image, your signature image, your bank details, partner phone numbers. The page asks for them in "Setup" and keeps them on
the device only (if you tick "Remember"). Default is: forget everything when the page is closed.

## Use
1. Setup (once per device): choose your seal PNG and your signature PNG, type bank details and partners, Save.
2. Fill the customer, let the customer sign in the box, choose the e-stamp photo.
3. The preview regenerates 0.6 s after every change. Download each PDF, or tick several and "Join ticked into one PDF".
4. Seals, signatures and details can be switched on/off in Setup (for example no sign at the bottom of the last page).

## Setup (button at the top right)
Choose your seal PNG, type address, bank details and partners, and use the table to show/hide each seal or signature, change its size (%)
and nudge it left/right or up/down. The preview updates as you change things. Tick "Remember" only if you want them kept on this device.

## Signature
Either sign on the screen, or choose "Use a photo of the signature" (dark ink on plain white paper). The page removes the paper
background and shows a preview on a checkerboard; the slider adjusts it. The photo never leaves the device.

The "Signature size" slider under the signature box makes every customer signature bigger or smaller (photos come in different sizes);
Setup can fine-tune each place separately.

## Documents (current rules)
Invoice: no signature or seal. Agreement last page: the customer sign only in front of First Party "Sign", and the seal with sign
in front of Second Party "Sign"; nothing at the bottom of the last page. Pages 1-3 of the Annexure keep the bottom seal and customer sign.

## Meter documents (new)
Fill "Meter details" (Solar or Net switch, make, serial no., price before GST, bill no. and date). Two more documents then appear as tabs:
- Meter Bill: challan/invoice for the meter, with CGST + SGST (default 18% total, change it in Setup). Your GSTIN, phones, email and address come from Setup.
- Meter Test Application: the request letter to the AEN, AVVNL Bhilwara. The guideline wording is editable in Setup.
Both are unticked in the download list by default; tick them to include them in "one by one", ZIP or Join. Seal and sign are off by default (turn on in Setup).

## Download several documents
Tick the documents, then "one by one" (separate PDFs, one after another; your browser may ask permission to download several files)
or "as one ZIP" (separate PDFs inside a ZIP). "Join" makes a single PDF if you want one.

## Not included (needs saved data): customer list, payments ledger, file checklist, backups, licence lock.
