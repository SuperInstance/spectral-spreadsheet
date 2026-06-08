# spectral-spreadsheet

**A browser-based spreadsheet where cells hold graphs, formulas compute conservation ratios, and every number has spectral meaning.**

A zero-dependency single HTML file — the frontend companion to the SuperInstance spectral graph libraries. Type eigenvalue formulas, build adjacency matrices, and watch CR, Fiedler vectors, and spectral gaps update in real-time.

## What This Gives You

- **Dark-themed spreadsheet UI** — GitHub-style monospace grid with formula bar
- **Spectral cell types** — cells can hold graphs, eigenvalues, CR values, or plain numbers
- **Live computation** — changes propagate instantly through the formula dependency graph
- **CR coloring** — high CR cells glow green, low CR cells glow red
- **Zero dependencies** — one HTML file, open in any browser

## Quick Start

```bash
open index.html
# or
python3 -m http.server 8000
```

Click cells, type formulas, press Enter. The formula bar shows the current cell reference and type. The status bar shows summary statistics.

## Cell Types

| Type | Color | Description |
|------|-------|-------------|
| `graph` | Accent | Adjacency matrix data |
| `formula` | Blue | Computed from spectral formulas |
| `error` | Red | Computation failed |
| Default | — | Plain numeric |

## How It Fits

The spectral spreadsheet is the interactive frontend for:

- **[spectral-graph-core](https://github.com/SuperInstance/spectral-graph-core)** — The Rust engine it could wrap
- **[spectral-graph-v2](https://github.com/SuperInstance/spectral-graph-v2)** — CR, Fibonacci growth, adaptive thresholds
- **[topology-lab](https://github.com/SuperInstance/topology-lab)** — The full interactive visualization lab

## License

MIT

Part of the [SuperInstance](https://github.com/SuperInstance) ecosystem.

---

## 🚢 Fleet Integration

Part of the SuperInstance spreadsheet ecosystem. Uses the same ternary {-1,0,+1}
values as the 220+ repo MIDI fleet.

**Related Repos:** fleet-ternary-music, fleet-orchestra, fleet-arm-compat
