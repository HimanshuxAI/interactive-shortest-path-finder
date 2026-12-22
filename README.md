# Interactive Shortest Path Finder

Build a weighted graph in the browser and watch Dijkstra's algorithm run on it step by step.

Live demo: <https://interactive-shortest-path-finder.vercel.app>

Add and drag nodes, connect them with weighted edges, pick a source and a target, then play, pause or scrub through the search. The queue tray and narration panel show what the algorithm is doing at each step, and the graph is saved to localStorage so a refresh keeps your work. A standalone CampusPath page lives at `public/campuspath.html`.

## Run locally

```bash
npm install
npm run dev
```

Other scripts: `npm run build`, `npm run preview`, `npm run lint`, `npm test`.

## Layout

- `src/algorithms/dijkstra.ts`: step generator shared by the UI and the tests.
- `src/graph/`: canvas, nodes, edges, store and localStorage persistence.
- `src/panels/`: toolbar, timeline, queue tray, narration and export menu.
- `src/algorithms/dijkstra.test.ts`, `src/graph/graphState.test.ts`, `src/graph/svgExport.test.ts`: Vitest coverage for path finding, graph state and SVG export.

## Controls

- Space: play or pause playback
- Left / Right arrows: previous or next step
- Cmd/Ctrl+Z, Shift+Cmd/Ctrl+Z: undo and redo
- Export the graph as JSON or an image from the toolbar

## License

MIT
