# Images folder

Drop your photos here, then update `index.html` to point at them.

## Quick recipe to swap a gallery placeholder for a real photo

1. Save your photo in this folder, e.g. `images/birthday-cake.jpg`.
2. Open `index.html` and find the gallery section.
3. Replace one of the placeholder tiles, like:
   ```html
   <button class="gallery-item" data-emoji="🎂" data-caption="Birthday cakes">
     <span aria-hidden="true">🎂</span>
   </button>
   ```
   with:
   ```html
   <button class="gallery-item" data-caption="Birthday cake for Sara">
     <img src="images/birthday-cake.jpg" alt="Three-tier birthday cake with pink frosting">
   </button>
   ```
4. The lightbox will automatically show the larger image when someone clicks the tile.

## Photo tips

- Square crops look best in the gallery (the grid is square tiles).
- Aim for ~800-1200px on the long side, JPG or WebP, under ~300KB each — bigger files just slow the page.
- Bright, well-lit overhead shots photograph beautifully for baked goods.
- Write a short, descriptive `alt` for each image — it helps screen readers and SEO.

## Your portrait photo (about section)

In `index.html`, find the about section and replace the `<div class="photo-placeholder">` block with:

```html
<img src="images/janet.jpg" alt="Janet in her kitchen">
```
