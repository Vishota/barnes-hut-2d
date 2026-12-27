# barnes-hut-2d

A quadtree and a Barnes–Hut n-body solver in TypeScript: `Boundary` and `QuadTree` in `src/QuadTree.ts`, the solver in `src/BarnesHut.ts`, `Point` in `src/Point.ts`.

```sh
npm install
npm test          # vitest: the tree and the solver
npm run build     # webpack build into dist/
```

A study piece from May 2025. The tree is built once and does not follow moving points; the last commit leaves this as a todo.

README written with AI assistance.
