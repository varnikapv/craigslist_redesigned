# craigslist_redesigned

A modern redesign of the Chennai Craigslist homepage — still type-heavy and dense, just brought into the modern era. Editorial serif headings, hairline newspaper column rules, a live data ticker, and clip-path text-wipe hover animations. Single HTML file, zero dependencies, automatic dark mode.

![craigslist redesigned — dark mode](screenshot.png)

## Run it

```sh
python3 -m http.server 8901
# open http://localhost:8901
```

## Highlights

- Clip-path text wipe on every category link, pure CSS
- Fraunces serif display headings + Inter UI type
- Sticky frosted-glass header with pill search (⌘K)
- Dark/light via `prefers-color-scheme`, motion respects `prefers-reduced-motion`
- Fully responsive: 5-column desktop → 2-column tablet → dense mobile
