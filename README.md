# PlasticForge — Paint Database Scraper

Builds a normalized database of model paints by combining two sources:

1. **The Army Painter store** (Shopify `products.json`) — catalog data: name,
   range, SKU, size, price, image, availability.
2. **mini-paint-convert** — reference hex codes and cross-brand equivalents
   (Citadel, Vallejo Game Color, Vallejo Model Color) with match deltas.

The two are joined on paint name (with a fuzzy fallback for source-side typos).
Output is **SQLite + CSV**, and the whole thing is **re-runnable on command**.

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Usage

```powershell
# Scrape every configured range into data/paints.db
.\.venv\Scripts\python.exe main.py scrape

# Scrape a single range
.\.venv\Scripts\python.exe main.py scrape --range warpaints-fanatic

# Image options
.\.venv\Scripts\python.exe main.py scrape --skip-images      # catalog only, no downloads
.\.venv\Scripts\python.exe main.py scrape --force-images     # re-download existing images
.\.venv\Scripts\python.exe main.py scrape --images-dir D:\paints\img

# Export the database to CSV (data/paints.csv, equivalents.csv, paints_wide.csv)
.\.venv\Scripts\python.exe main.py export

# Quick counts / list configured ranges
.\.venv\Scripts\python.exe main.py stats
.\.venv\Scripts\python.exe main.py ranges

# Build the static GitHub Pages site (images + JSON API) into another folder
.\.venv\Scripts\python.exe main.py publish `
  --base-url "https://USER.github.io/REPO" --docs-dir "..\paint-api-repo"
```

To go live, see **[PUBLISH_GUIDE.md](PUBLISH_GUIDE.md)** — a full walkthrough
from creating the public repo to testing the API with Bruno.

Re-running `scrape` is idempotent: paints upsert on `(brand, sku)` and
equivalents on `(paint_id, brand)`, so prices/availability refresh in place
without creating duplicates.

## Output

- `data/paints.db` — SQLite database (the source of truth for a future API).
- `data/images/` — downloaded product images, named by SKU (e.g. `WP3001P.jpg`).
  Downloads are idempotent (existing files are reused; use `--force-images` to
  refresh). Each paint row stores both `image_url` (remote) and
  `local_image_path` (local copy).
- `data/paints.csv` — the `paints` table.
- `data/equivalents.csv` — cross-brand matches, long form (one row per match).
- `data/paints_wide.csv` — denormalized: one row per paint with equivalent
  brands flattened into columns (convenient for spreadsheets).

### Schema

`paints`
| column | notes |
|---|---|
| id | primary key |
| brand | e.g. "The Army Painter" |
| range | family, e.g. "Warpaints Fanatic" |
| series | sub-line parsed from the title, e.g. "Warpaints Fanatic Metallic" |
| name | bare colour name, e.g. "Matt Black" |
| sku | e.g. "WP3001P" |
| barcode | EAN if present |
| size_ml | from the per-range default map (not in Shopify JSON) |
| price, currency | store price (currency configured in `config.py`) |
| available | 1/0 stock flag |
| hex | reference hex from mini-paint-convert |
| image_url | remote product image URL |
| local_image_path | path to the downloaded local copy |
| source_url | product page |
| updated_at | last scrape time (UTC) |

`equivalents` — one row per (paint, reference brand): `brand, name, code, hex,
delta`. `delta` is the colour-match distance (lower = closer).

## Adding another range (e.g. SpeedPaint)

Edit `scraper/config.py` and add an entry to `RANGES`. You need four things:
the Shopify collection handle (from the store URL), the mini-paint-convert
page URL, the brand label, and the default bottle size. A commented example is
in the file. Then `scrape --range <key>`.

## Notes & known limitations

- **Size (ml)** comes from a per-range default in `config.py` (Fanatic = 18ml),
  because the Shopify feed only exposes weight in grams.
- **Currency** is configured in `config.py` (`CURRENCY`), since `products.json`
  does not state it. Verify it matches the store's actual currency.
- **Unmatched paints**: Metallics, Effects, Washes, varnishes and multi-paint
  Sets have no entry on the colour-conversion chart (they aren't colour-matched
  there), so they are stored with catalog data but no `hex`/equivalents. This is
  expected.
- **Sets/bundles**: a few bundle products (e.g. "Mega Set") share the Shopify
  `product_type` of "Paint" and are currently kept. Filter them later if needed.
- Be polite: the scraper sends a descriptive User-Agent and pauses between
  paged requests. Both sources are public; check their terms before heavy use.
