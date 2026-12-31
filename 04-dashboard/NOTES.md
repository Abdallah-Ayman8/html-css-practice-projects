# Dashboard

Design: **Verve Goods** orders dashboard - admin app, light theme.

Stitch project: https://stitch.google.com/projects/1731878229924813511

Design image: `design.png`

What it covers: app shell with sidebar, KPI cards, revenue chart, sales breakdown, data table with status pills and pagination, top products, task list. Charts are CSS only.

Built project goes in this folder.

## Built

Plain HTML and CSS, no JavaScript.

- `index.html` - the page
- `style.css` - all the styling, commented section by section in the order the page is read
- `fonts.css` - the three web fonts, loaded from `fonts/`
- `fonts/alata-400.woff2` - Alata 400 (headings and the big figures)
- `fonts/instrument-sans-var.woff2` - Instrument Sans variable (body)
- `fonts/red-hat-mono-500.woff2` - Red Hat Mono 500 (order numbers)
- `img/product-1..5.jpg` - the five product thumbnails in Top products
- `img/avatar.jpg` - the account photo in the sidebar

Open `index.html` in a browser. Everything is local, so it works offline.

Notes:

- The product thumbnails and the account photo are cropped from the design, so they are design assets rather than real product shots.
- All three fonts are SIL Open Font License, self-hosted as woff2.
- The chart, the sparklines and the donut are inline SVG, drawn by hand. No chart library.
- The filter tabs, the date range, the search box and the page numbers are there for the look; without JavaScript they do not filter or page. The task checkboxes are real checkboxes, so they tick.
- The design has no Export or Share buttons - those chips in the Stitch canvas belong to Stitch, not to the dashboard - so the top bar has the title, search, date range and notifications only.
- Under 900px the sidebar becomes a strip across the top; under 640px the figures go one per row and each order row becomes its own small card with the column name beside each value, so nothing scrolls sideways.
- Checked at 1440px and 390px wide: no horizontal scrolling at either size.
