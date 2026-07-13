# alpha-hover

A side-by-side demo of two ways to make a `:hover` effect respect a
cut-out image's silhouette instead of its bounding box.

- **Naive (bbox)** — plain CSS `:hover` on the rectangle, flat colour
  overlay. Bleeds into the transparent gaps between the star's points.
- **Alpha-aware (pixel)** — the PNG's alpha channel is cached into a
  `Uint8Array` on load; each `mousemove` does a single array lookup to
  test whether the cursor sits on an opaque pixel, and only opaque
  pixels get recoloured (via a canvas-generated tint image).

## Run locally

Just open `index.html` in a browser, or serve the folder:

```
python3 -m http.server
```

## Deploy to GitHub Pages

```
git init
git add .
git commit -m "alpha-hover star demo"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

Then in the repo's **Settings → Pages**, set the source to the `main`
branch, root folder.

## License

MIT
