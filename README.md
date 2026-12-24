# Print, Copy, Scan

A step-by-step guide for library customers who want to print, photocopy or scan. It asks a few questions (what you want to do, how many pages, paper size, colour, whether you have a library card and credit) and then shows the cost and the instructions for that case.

It was built as a concept for Georges River Libraries. It is a prototype only, not an official council service.

## What it does

- Six interface languages: English, Mandarin (Simplified Chinese), Cantonese (Traditional Chinese), Nepali, Italian and Greek. The translations have not all been checked by native speakers.
- Works out the cost from the page count, paper size and colour.
- Shows printing instructions for a library PC, a Quick Print PC, a USB drive or a personal device (print by email), plus photocopying and scan-to-USB instructions.
- Explains how to add money to a library card, check a balance, or buy a guest ticket.

It does not connect to the print management system, the library catalogue or any payment service. Nothing is sent or saved.

## Prices and procedures

The prices (A4 black and white $0.40, A3 black and white $0.70, A4 colour $0.80, A3 colour $1.40, scanning $0.10 a page) and the step-by-step procedures are hard-coded in `index.html` and `index.js`. They reflect the library's setup when the app was written and need checking against current prices and equipment before any real use.

## Run it locally

It is a static page with no build step required. Either:

- open it through any local web server, for example `python3 -m http.server` in this folder, then go to http://localhost:8000/; or
- with Node.js 18 or later, run `npm install` then `npm run dev` and open the address Vite prints.

`npm run build` produces a copy in `dist/`, but the files in the repository root can be published as they are.

## Publish to GitHub Pages

GitHub Actions is not used. In the repository, go to Settings, Pages, and set the source to "Deploy from a branch", branch `main`, folder `/ (root)`. The site is then served at https://cwrigh13.github.io/Print-Copy-Scan/.

## Files

- `index.html` - page structure and the price lists.
- `index.js` - translations, the question flow and cost calculation.
- `index.css` - styles.

## Author

Built by [Court Laszlo Wright](https://www.cwrigh13.com/).

## Licence

MIT. See [LICENSE](LICENSE).
