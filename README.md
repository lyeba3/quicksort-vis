# Quicksort Visualizer

An interactive, black-and-white visualizer for the Quicksort algorithm — built with plain HTML, CSS, and vanilla JavaScript. No frameworks, no build step, no dependencies.

![Sort it visually](https://img.shields.io/badge/algorithm-quicksort-white?style=flat-square)

## Features

- **Real partitioning, fully visualized** — uses the Lomuto partition scheme (last element as pivot), and every comparison, swap, and partition is generated as an explicit step so the animation is always algorithmically correct, not faked.
- **Live pointer flags** — `p` (pivot), `i`, and `j` markers float above the bars and track the actual variables used inside the algorithm.
- **Call stack panel** — shows the real recursive call stack (e.g. `[0..11] → [0..5] → [0..2]`) as it grows and shrinks.
- **Step controls** — Play / Pause, Step forward, Step back, and Reset, so you can rewind and inspect any moment.
- **Custom input** — type your own comma-separated array (`9, 2, 7, 1, 5`) to sort exactly the data you want.
- **Adjustable size & speed** — sliders for array size (5–60 elements) and playback speed.
- **Live counters** — comparisons, swaps, and current step index update in real time.
- **Keyboard shortcuts** — `Space` play/pause, `→` step forward, `←` step back, `R` shuffle.
- **Pure black & white design** — every visual state (default, in-range, comparing, pivot, sorted) is communicated with contrast, opacity, and pattern instead of color.

## How to run it

No installation or build tools are required — it's a single static HTML file.

**Option 1 — just open it**
Double-click `index.html`, or right-click → "Open with" your browser.

**Option 2 — VS Code Live Server (recommended for the smoothest experience)**
1. Install the "Live Server" extension in VS Code.
2. Right-click `index.html` → **Open with Live Server**.

**Option 3 — quick local server**
```bash
# Python 3
python3 -m http.server 8000
# then open http://localhost:8000 in your browser

# or Node
npx serve .
```

## Project structure

```
.
├── index.html   # everything: markup, styles, and the visualizer logic
└── README.md
```

Everything lives in one file by design — easy to clone, easy to run, easy to grade.

## How the visualization is generated

Instead of animating with timers sprinkled through the sorting function, the algorithm runs once up front and records a full timeline of "frames" (array state + which indices are being compared/swapped/pivoted + a human-readable message + the live call stack). The UI then simply plays back, steps through, or rewinds that timeline. This keeps the algorithm implementation itself clean and correct, and guarantees the visuals can never drift out of sync with what Quicksort is actually doing.

## Algorithm complexity

| | Time | Space |
|---|---|---|
| Best case | O(n log n) | O(log n) |
| Average case | O(n log n) | O(log n) |
| Worst case | O(n²) (already-sorted/reverse-sorted input with last-element pivot) | O(log n) |

Quicksort is in-place and **not stable**.

## License

Free to use for coursework, learning, or anything else.
