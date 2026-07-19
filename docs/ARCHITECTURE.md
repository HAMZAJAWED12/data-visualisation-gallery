# Architecture

How the gallery is wired together, and how to add a visualisation of your own. Read alongside the top-level [`README.md`](../README.md).

## Big picture

There is exactly one p5.js canvas and one global `gallery` object. The gallery holds every visualisation, builds the navigation menu, and delegates drawing to whichever visualisation is currently selected.

```
index.html
   └── loads p5 + every *.js visualisation + gallery.js
        └── sketch.js  setup()
             ├── createCanvas(1600, 800)
             ├── gallery = new Gallery()
             └── gallery.addVisual(new EachVisualisation())   ×13
                      │
                      ├── builds an <li> menu item
                      └── calls vis.preload()   (loads CSV / images)

        sketch.js  draw()   ← every frame
             └── gallery.selectedVisual.draw()
```

Clicking a menu item calls `gallery.selectVisual(id)`, which runs the outgoing visualisation's `destroy()`, swaps `selectedVisual`, then runs the incoming one's `setup()`.

## Core files

### `sketch.js`
The p5 entry point. `setup()` creates the canvas, instantiates the `Gallery`, and registers all thirteen visualisations. `draw()` forwards each frame to the selected visualisation, or prints the double-click hint when nothing is selected.

### `gallery.js`
The `Gallery` constructor:

- **`addVisual(vis)`** — validates that the visualisation has an `id` and `name`, rejects duplicate ids, pushes it onto `this.visuals`, creates the menu `<li>` with hover/click handlers, and calls `vis.preload()` if defined.
- **`findVisIndex(visId)`** — linear lookup by id.
- **`selectVisual(visId)`** — calls `destroy()` on the outgoing visualisation, sets `selectedVisual`, calls `setup()` on the incoming one, and re-enables `loop()` in case the previous visualisation paused it.

Because `gallery` is global, it doubles as a debugging handle — open the browser console and inspect `gallery.visuals` or `gallery.selectedVisual` while the sketch runs.

### `helper-functions.js`
Shared utilities used across visualisations, most notably `stringsToNumbers()` for converting a p5 `Table` column of strings into numbers.

### `pie-chart.js` / `donutChart.js`
Reusable chart components. Both take a centre position and diameter at construction, then expose `draw(data, labels, colours, title)`. `PieChart` is used by *Tech Diversity: Race*; `DonutChart` by *F-1 WINS*.

## The visualisation contract

Every visualisation is a constructor function. The gallery only requires `id`, `name` and `draw`; the rest are optional hooks:

| Member | Required | Called when | Purpose |
|---|---|---|---|
| `this.name` | yes | — | Label shown in the menu |
| `this.id` | yes | — | Unique identifier, no special characters |
| `this.preload()` | no | once, on `addVisual` | Load CSVs/images via `loadTable()` / `loadImage()` |
| `this.setup()` | no | on selection | Create DOM elements, set text size, etc. |
| `this.draw()` | yes | every frame while selected | Render the chart |
| `this.destroy()` | no | on deselection | Remove DOM elements created in `setup()` |

Most visualisations also carry a `this.layout` object holding margins, padding, grid flags and tick-label counts — the shared convention for positioning a plot inside the canvas.

### Asynchronous loading

`preload()` is called by the gallery rather than by p5's own preload phase, so data arrives asynchronously. The established pattern is a `loaded` flag set from the `loadTable` callback, with `draw()` bailing out (or rendering a "Loading data…" message) until it flips true:

```js
this.loaded = false;
var self = this;

this.preload = function() {
  this.data = loadTable('./data/my-data.csv', 'csv', 'header',
    function(table) { self.loaded = true; });
};

this.draw = function() {
  if (!this.loaded) return;
  // …render
};
```

## Adding a new visualisation

1. Create `MyVisualisation.js` following the contract above.
2. Add `<script src="MyVisualisation.js"></script>` to `index.html`, above the `gallery.js` tag.
3. Add `gallery.addVisual(new MyVisualisation());` inside `setup()` in `sketch.js`.
4. Drop the dataset into `data/` and reference it with a path relative to the project root (`./data/…`).

## Known issues & gotchas

- **Serve over HTTP.** `loadTable()` requests are blocked under `file://`. Use a local static server (see README).
- **`destroy()` reloads the page.** Several extension visualisations call `window.location.reload(true)` to tear down their dropdowns. This is a blunt cleanup and is why a double-click is needed on those menu items. Replacing it with targeted `element.remove()` calls would be the clean fix.
- **Fixed canvas size.** The canvas is hard-coded to 1600×800 and layouts assume that space, so the gallery is not responsive.
- **Duplicated layout code.** The `layout` object (margins, padding, tick counts) is redefined in almost every visualisation rather than shared; factoring it into a common module would cut a lot of repetition.
