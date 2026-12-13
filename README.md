# Banyatank

Weekly Aldi and Lidl catalog deals in Hungary, as a phone-friendly page you can add to your home screen.

Live site: https://pipekorsi.github.io/banyatank/

## How it works

- `index.html` is the whole app (no build step).
- `data/products.json` holds one entry per deal.
- `img/` holds one small photo per deal, named `<store>-<product code>.jpg`.
- `sw.js` and `manifest.webmanifest` make it installable and usable offline.

## Weekly update

1. Add the new deals to `data/products.json`.
2. Put each cropped photo in `img/`.
3. Remove deals that ended more than about two weeks ago, with their photos.
4. Commit and push to `main`. GitHub Pages republishes in a minute or two.

## Fields in `products.json`

| Field | Meaning |
|---|---|
| `n`, `b` | Product name, brand |
| `st` | Store: `aldi` or `lidl` |
| `c` | Category: `produce`, `meat`, `dairy`, `bakery`, `pantry`, `frozen`, `drinks`, `household`, `snacks`, `clothing` |
| `p`, `o` | Sale price, original price (`null` if none), in Ft |
| `pk`, `up` | Pack size, unit price text |
| `code` | Store product code |
| `s`, `e` | First and last day of the sale (`YYYY-MM-DD`); `e` is `null` while stocks last |
| `stock` | `true` when the catalog says the sale runs while stocks last |
| `note` | Optional extra details |
| `img` | Path to the photo |
