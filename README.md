# alpha-hover

Demo comparing two `:hover` approaches on a star-shaped image: naive
bounding-box hover vs. alpha-aware pixel hover.

## Run

Open `index.html` in a browser.

## Use the alpha-aware hover in your own project

The technique in `index.html` (see the `<script>` block) works on any PNG
with transparency. To reuse it:

1. Wrap your image in a positioned container, and add a second `<img>`
   on top for the tint overlay:

   ```html
   <div class="target" style="position: relative; width: 300px; height: 300px;">
     <img class="base" src="your-image.png" crossorigin="anonymous"
          style="width: 100%; height: 100%; object-fit: contain;">
     <img class="tint" style="position: absolute; inset: 0; width: 100%;
          height: 100%; object-fit: contain; opacity: 0;
          transition: opacity 180ms ease; pointer-events: none;">
   </div>
   ```

2. On load, read the image's pixels into a canvas, cache the alpha
   channel in a `Uint8Array`, and pre-render a tinted copy for the
   overlay (see `prepare()` in `index.html:309-336`).

3. On `mousemove`, convert the cursor position into image-pixel
   coordinates (accounting for `object-fit: contain` letterboxing) and
   look up the alpha value at that pixel — only show the tint if it's
   non-zero (see `hitTest()` in `index.html:348-364` and the
   `mousemove` handler at `index.html:375-378`).

4. Your image must be same-origin or served with CORS headers (hence
   `crossorigin="anonymous"`), otherwise `getImageData` will throw a
   security error.

Copy the whole `<script>` block from `index.html` as a starting point —
swap `star.png` for your image and adjust the `ACCENT` colour.

## License

MIT
