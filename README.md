# layerchart: Voronoi tooltip writes `<path d="M-Infinity,…">`

With layerchart 2.17.1, a radial `LineChart` with `tooltip: { context: { mode: 'voronoi' } }` and the
default `radius` (`Infinity`) renders one disabled `CircleClipPath` per Voronoi
cell. `ClipPath.svg.svelte` writes its `<clipPath><path d>` even when
`disabled`, and `CircleClipPath` builds that path from `r = Infinity`:

```html
<path d="M-Infinity,30 aInfinity,Infinity 0 1,0 Infinity,0 aInfinity,Infinity 0 1,0 -Infinity,0 Z">
```

## Run

```sh
npm install
npm run dev
```

Open the page in a Chromium-based browser and check the console:

```
Error: <path> attribute d: Expected number, "M-Infinity,30 aIn…".
```

There's one error per category (3 here). The invalid paths are under
`.lc-voronoi-g clipPath path` in the Elements panel.

## Svelte versions

| svelte | `<path d="M-Infinity…">` in the DOM | console errors |
|---|---|---|
| 5.60.1 | 3 | 0 |
| 5.60.2 / 5.63.0 | 3 | 3 |

To compare, set `"svelte": "5.60.1"` in `package.json` and reinstall. The DOM
is the same; Svelte 5.60.2 creates nodes with `importNode` instead of
`template.content.cloneNode` (sveltejs/svelte#19561), and Chromium only reports
an invalid `d` on nodes owned by the page's document.
