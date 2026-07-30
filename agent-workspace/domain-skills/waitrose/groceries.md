# Waitrose — Groceries Search & Trolley

Driving `waitrose.com/ecom` to build or edit a delivery basket. Field-tested against a
logged-in UK account; search and product-tile selectors re-verified 2026-07-30.

The trolley is **account-level and server-side** — edits appear in any browser signed into the
same account, and an already-started order is picked up automatically. **Do not check out.**
Build the basket and hand back to the user; payment and slot selection are theirs.

## Auth

Requires a signed-in session in the browser profile. A one-time interactive login persists;
unauthenticated visits still render search results but no trolley controls, so treat a page with
product tiles and zero `addButton`s as a signed-out session rather than an empty result.

## Key URLs

```python
new_tab("https://www.waitrose.com/ecom/shop/search?searchTerm=strawberries")  # first visit
wait_for_load()
wait(2.5)  # tiles hydrate after readyState=complete
```

| Page | URL |
|---|---|
| Groceries home | `/ecom/shop/browse/groceries` |
| Search | `/ecom/shop/search?searchTerm=<url-encoded>` |
| Trolley | `/ecom/shop/trolley` |

Search is server-rendered, so results are in the HTML once JS settles. Use `goto_url()` for
subsequent navigations in the same session.

## Product tiles

Tiles appear as `<article>` elements on both search results and the trolley. Each contains
product links of the form:

```
/ecom/products/<slug>/<lineNumber>-<a>-<b>
```

The leading number is the **lineNumber** — the stable identifier for a specific product. In
`/ecom/products/waitrose-strawberries/088067-372145-45059`, that is `088067`.

**A single tile contains several links to the same product** (image, title, and detail anchors all
point at it), so a naive `querySelectorAll` over product links returns roughly three entries per
product. Always dedupe by lineNumber:

```python
import json

products = json.loads(js("""JSON.stringify(
  Array.from(new Map(
    Array.from(document.querySelectorAll('a[href*="/ecom/products/"]')).map(a => {
      const m = a.getAttribute('href').match(/\\/ecom\\/products\\/([^/]+)\\/(\\d+)-/);
      return m ? [m[2], {lineNumber: m[2], slug: m[1], href: a.getAttribute('href')}] : null;
    }).filter(Boolean)
  ).values())
)"""))
```

Prefer the slug for the product name — the visible name node is an `aria-label` of the form
"view product details for ...", and the slug is cleaner to match against. Price is in
`[class*=price]` within the article.

## Adding items — drive the app's own buttons

The stepper controls carry stable `data-testid`s:

| Selector | State |
|---|---|
| `button[data-testid=addButton]` | Before the item is in the trolley |
| `button[data-testid=trolleyPlusButton]` | After adding — increment |
| `button[data-testid=trolleyMinusButton]` | After adding — decrement |
| `input[data-testid=inputProductAmount]` | Current quantity |

To set quantity N: click Add (takes it to 1), then Plus N-1 times. To remove: Minus down to 0.

Leave roughly 0.5s between clicks — the app debounces and re-renders — and **re-query the row on
every iteration when working on the trolley page**. Rows detach from the DOM after each change, so
caching an element reference makes the loop spin against stale nodes.

## Do not replay the add API

For reference only: adding is a `POST /api/graphql-prod/graph/live?clientType=WEB_APP&tag=add-item`
carrying an `addItemToTrolley` mutation. It authenticates with a short-lived **in-memory bearer
token**, not a cookie, so a raw `fetch` replay from the page returns `401 Unauthorised` even in a
fully signed-in session. Clicking the real buttons is both simpler and the only thing that works.

## Gotchas

- **Fresh-produce searches get hijacked by drinks and accessories.** This is the single biggest
  source of wrong items. Verified 2026-07-30: of the 50 results for `strawberries`, the first is a
  strawberry and lime *juice* and the third is a set of strawberry *peelers*. The same pattern hits
  `watermelon` (soda) and `corn on the cob` (holders). A slug filter such as
  `juice|drink|soda|smoothie|holder|peeler|lolly` removes most of it, but treat that list as a
  starting point rather than a guarantee — the accessory categories vary by search term. For
  anything perishable, confirm the chosen slug or let the user pick by lineNumber before adding.
- **Wait ~2.5s after `wait_for_load()`** before querying tiles.
- **Waitrose does not sell bagged party ice for delivery** — searches surface empty self-seal
  freezer bags instead, usually out of stock. Source ice elsewhere.
- **The trolley's "N items" count is total units, not distinct lines** — three of one product reads
  as 3, not 1. Count deduped lineNumbers if you need distinct products.
