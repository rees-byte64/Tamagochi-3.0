# Tamagochi 3.0 — Circular AMOLED Digital Companion

Offline, zero-dependency HTML5 digital companion prototype designed for a **466×466 circular AMOLED display** and architected for future C++ / LVGL porting to ESP32-S3 round AMOLED hardware.

Open `index.html` or `companion_amoled.html` in a browser to play locally. GitHub Pages serves `index.html`, which opens the companion at its existing URL.

Fluff's Canvas renderer uses the coat, eyes, and expression tiles in `assets/fluff/fluff-reference.webp`, assembled from the supplied portrait and a matching fur fill for the closed expressions. The renderer can also use `assets/fluff/fluff-game.webp`, baked from `Fluff-Portrait.blend`, when the reference atlas is unavailable. Keep the `assets` folder next to the HTML files when playing offline.
