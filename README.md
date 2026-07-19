# Data Visualisation Gallery

An interactive data visualisation gallery built with [p5.js](https://p5js.org/). Thirteen visualisations share a single canvas and a click-through menu, each rendering a different real-world dataset — from the UK gender pay gap and global surface temperature to F1 wins, GPU prices and the biggest economies in Europe.

![p5.js](https://img.shields.io/badge/p5.js-1.x-ED225D)
![JavaScript](https://img.shields.io/badge/JavaScript-ES5-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

> Academic note: built for a university Introduction to Programming coursework (data visualisation case study). Five visualisations come from the coursework brief; the remaining eight are my own extensions.

---

## Running it

The visualisations load CSV files with `loadTable()`, so opening `index.html` directly with `file://` will fail on browser CORS rules. **Serve the folder over HTTP instead:**

```bash
# Python 3
python -m http.server 8000
```

Then open <http://localhost:8000>.

Any static server works — VS Code's *Live Server* extension, `npx serve`, or `php -S localhost:8000`.

No build step and no install: p5.js is vendored in `lib/`.

---

## The visualisations

Click a name in the left-hand menu to load it.

### Coursework core

| Visualisation | Chart type | Dataset |
|---|---|---|
| **Tech Diversity: Gender** | Stacked bar chart | `data/tech-diversity/gender-2018.csv` |
| **Tech Diversity: Race** | Pie chart with company dropdown | `data/tech-diversity/race-2018.csv` |
| **Pay gap by job: 2017** | Scatter plot (x = % female, y = pay gap, size = job count) | `data/pay-gap/occupation-hourly-pay-by-gender-2017.csv` |
| **Pay gap: 1997–2017** | Line graph over time | `data/pay-gap/all-employees-hourly-pay-by-gender-1997-2017.csv` |
| **Climate Change** | Line graph over a temperature-mapped gradient background | `data/surface-temperature/surface-temperature.csv` |

### My extensions

| Visualisation | Chart type | Dataset |
|---|---|---|
| **Weekly Deaths by Week** | Bar chart with axes | `data/Weekly-deaths/weeklydeathsweek222024.csv` |
| **F-1 WINS** | Donut chart with driver/team dropdown | `data/F1_2022_data.csv` |
| **Nuclear-Power** | Plotted point series | `data/Nuclear_Electricity_Statistics_2022.csv` |
| **GPU-PRICES** | Line + point plot with axes | `data/GPU_Price_Index.csv` |
| **Air Crashes Over Time** | Line plot of fatal accidents per million flights | `data/fatal-airliner-accidents-per-million-flights.csv` |
| **US-Presidents** | Custom vertex shape plot | `data/US-Presidents.csv` |
| **World-Cup (1930–2022)** | Image-backed chart of tournament winners | `data/world_cup.csv` + `data/image.jpg` |
| **Economy Of Europe** | Animated "mountains" — top 10 European economies by GDP, each triangle growing in sequence | `data/Economy_Indicators.csv` |

---

## Known quirk

Several of the extension visualisations create DOM elements (dropdowns) and call `window.location.reload(true)` in their `destroy()` method to clean up. As a result the page refreshes when you click away from them.

**Double-click a menu item** to open those visualisations — a single click can trigger the refresh before the visual renders. This behaviour is also printed on the canvas at startup.

---

## Project structure

```
.
├── index.html                    # Loads p5, every visualisation script, and the gallery
├── sketch.js                     # setup()/draw(); registers all visualisations with the gallery
├── gallery.js                    # Gallery: menu building, selection, preload/setup/destroy lifecycle
├── helper-functions.js           # Shared utilities (e.g. stringsToNumbers)
├── pie-chart.js                  # Reusable pie chart component
├── donutChart.js                 # Reusable donut chart component
├── style.css
├── .eslintrc
├── lib/
│   ├── p5.min.js
│   └── p5.dom.min.js
├── data/                         # All CSV datasets (+ image.jpg)
└── *.js                          # One file per visualisation (see tables above)
```

---

## How the gallery works

Each visualisation is a plain constructor function exposing a small contract:

```js
function MyVisualisation() {
  this.name = 'Menu label';     // required — shown in the menu
  this.id   = 'unique-id';      // required — must be unique, no special characters
  this.preload = function() {}; // optional — load CSV/images (called once when added)
  this.setup   = function() {}; // optional — run when selected
  this.draw    = function() {}; // required — called every frame while selected
  this.destroy = function() {}; // optional — clean up DOM elements when deselected
}
```

Registering it takes one line in `sketch.js`:

```js
gallery.addVisual(new MyVisualisation());
```

…plus a `<script>` tag in `index.html`. The gallery builds the menu item, calls `preload()` immediately, and then drives `setup()` / `draw()` / `destroy()` as the user clicks around.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full walkthrough.

---

## Data sources

Datasets are stored under `data/`, several with an accompanying `source` file recording their origin. Topics span UK ONS pay and mortality statistics, global surface temperature records, aviation safety data, nuclear electricity generation, GPU pricing, F1 2022 results, FIFA World Cup history, US presidents and European GDP.

---

## License

Released under the MIT License — see [`LICENSE`](LICENSE). Note that the bundled p5.js library in `lib/` is distributed under its own LGPL licence, and the datasets remain the property of their original publishers.
