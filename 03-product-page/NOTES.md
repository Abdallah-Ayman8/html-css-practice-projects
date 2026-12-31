# Product page

Design: **Aero One** headphones - e-commerce product page, dark theme.

Stitch project: https://stitch.google.com/projects/15803573966642459341

Design image: `design.png`

What it covers: product hero with gallery, buy box, feature strip, spec tables, reviews, related products, footer.

Built project goes in this folder.

## Built

Plain HTML and CSS, no JavaScript.

- `index.html` - the page
- `style.css` - all the styling, commented section by section in the order the page is read
- `fonts.css` - the three web fonts, loaded from `fonts/`
- `fonts/wix-madefor-display-var.woff2` - Wix Madefor Display variable (headlines)
- `fonts/instrument-sans-var.woff2` - Instrument Sans variable (body)
- `fonts/source-code-pro-500.woff2` - Source Code Pro 500 (prices, spec values)
- `img/` - the hero photo, four gallery thumbnails and four related-product photos

Open `index.html` in a browser. Everything is local, so it works offline.

Notes:

- The product photos are cropped from the design, so they are design assets rather than real product shots.
- All three fonts are SIL Open Font License, self-hosted as woff2.
- The gallery thumbnails and the colour swatches are buttons with a current state and hover styling. Without JavaScript they do not swap the hero photo or the finish; that would need a script, and this project is HTML and CSS only.
- The "Add to cart" and "Buy now" buttons and the newsletter form have no back end; they post nowhere.
- The spec tables, the box contents and the reviews are plain lists and definition lists, so they reflow to one column on phones.
- Checked at 1440px and 390px wide: no horizontal scrolling at either size.
