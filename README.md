# Spectral Spreadsheet

**The Second Moment ⟨S²⟩ — Interactive Spectral Graph Theory in Your Browser**

A fully self-contained, single-page spreadsheet application with built-in spectral graph theory formulas, a visual graph editor, and real-time computation of Laplacian eigenvalues, spectral gaps, Fiedler vectors, conservation ratios, Cheeger constants, and graph alignment scores.

## Features

### Spreadsheet Engine
- **Full cell grid** — 10 columns × 20 rows with formula bar, cell references (A1, B3, etc.)
- **Multiple sheets** — tab-based sheet management
- **Formula support** — type `=FUNC(args)` to invoke spectral functions
- **CSV export** — export any sheet as CSV
- **Cell types** — values, formulas, graph objects, computed results

### Spectral Math Functions
All computations run client-side using Jacobi eigenvalue iteration:

| Formula | Description |
|---------|-------------|
| `=EIGEN(adjacency)` | Compute all eigenvalues of the graph Laplacian |
| `=LAPLACIAN(adjacency)` | Build the graph Laplacian L = D - A |
| `=SPECTRALGAP(adj)` | Compute λ₂ (first non-zero eigenvalue) |
| `=FIEDLER(adj)` | Compute the Fiedler vector (eigenvector for λ₂) |
| `=CONSERVATION(adj)` | Conservation ratio: Σλ²ᵢ / tr(L²) |
| `=CHEEGER(adj)` | Cheeger constant (edge expansion) |
| `=ALIGNMENT(adj1, adj2)` | Spectral alignment between two graphs |

### Graph Editor
- **Visual canvas** — click to add nodes, drag between nodes to add edges, right-click to delete
- **Adjacency matrix** — editable text area synced with the canvas
- **Real-time stats** — node count, edge count, density displayed live
- **Save to cell** — store graphs directly in spreadsheet cells

### Visualization
- **Spectrum bar** — bottom-of-screen visualization showing eigenvalue distribution
- **Color-coded cells** — high conservation = green, low conservation = red
- **Inline sparklines** — mini canvas charts within cells

## How to Use

1. Open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge)
2. No server, build step, or dependencies required — it just works
3. Use the graph editor to create graphs, then reference them in formulas
4. Click any cell and type a value or formula in the formula bar

### Quick Start

1. Click the graph icon in any cell to open the graph editor
2. Click the canvas to place 4-5 nodes
3. Drag between nodes to create edges
4. Click "Save to Cell" to store the graph
5. In another cell, type `=EIGEN(A1)` (or wherever your graph is) to see eigenvalues
6. Try `=CONSERVATION(A1)` to see the conservation ratio

## Mathematical Background

The **Second Moment** ⟨S²⟩ refers to the sum of squared eigenvalues of the graph Laplacian, normalized by tr(L²). This is the core conservation metric:

- **Conservation ratio** = Σ λ²ᵢ / tr(L²) = 1 always (by the cyclic property of trace), but the *distribution* of eigenvalue energy across the spectrum reveals structural information
- **Spectral gap** λ₂ measures graph connectivity — higher = more connected
- **Fiedler vector** partitions the graph into two communities
- **Cheeger constant** measures the bottleneck-ness of the graph

## Technical Details

- **Jacobi eigenvalue algorithm** — iterative rotation method for symmetric matrices, O(n²) per sweep
- **No dependencies** — pure HTML/CSS/JS, no libraries, no build tools
- **All computation client-side** — no server calls, no API keys
- **Dark theme** — designed for extended mathematical exploration sessions

## Connection to Conservation Spectral Framework

This spreadsheet is the **interactive playground** for the conservation spectral framework. Where other repos implement the math in Python/Rust for analysis pipelines, this repo makes it tangible — draw a graph, see its spectrum instantly, tweak the topology, watch eigenvalues shift. The conservation ratio becomes a live number you can optimize by adding/removing edges.

## Testing

Since this is a pure client-side HTML/JS application with no build system, testing is done via the built-in help system and manual interaction. To verify functionality:

1. Open `index.html` in a browser
2. Create a complete graph K₃ via the graph editor
3. Verify: `=EIGEN()` returns [0, 3, 3]
4. Verify: `=CONSERVATION()` returns expected value
5. Verify: `=SPECTRALGAP()` returns 3.0

For automated testing, the core math functions (`jacobiEigen`, `laplacian`, `eigenvalues`, `spectralGap`, `conservation`, `cheeger`) are pure functions that could be extracted and tested with any JS test framework.

## License

MIT

---

Part of the [OpenConstruct](https://github.com/SuperInstance) ecosystem — interactive tools for spectral graph exploration.

## Related Repos

- [conservation-spectral-v2](https://github.com/SuperInstance/conservation-spectral-v2) — Reference Python implementation
- [conservation-geometry](https://github.com/SuperInstance/conservation-geometry) — Geometric visualizations
- [conservation-composer](https://github.com/SuperInstance/conservation-composer) — Jazz composition using conservation principles
- [flux-flow-state](https://github.com/SuperInstance/flux-flow-state) — Interactive flow visualization
