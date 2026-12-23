# bench

Interactive benchmark display for **SubQ Savant 1.4 Free**.

Live: <https://bench-roan.vercel.app/>

- `index.html` — bench shell with the model name and a result view selector.
- `buttocks.html` — self-contained Three.js lower-body anatomy component (400 × 400 embeddable).

The 3D component is fully procedural: geometry, materials and shading are generated at runtime. Three.js is pinned to `0.170.0` and loaded from jsDelivr.

## Local preview

```sh
python3 -m http.server 8765
```

Then open <http://localhost:8765/>.
