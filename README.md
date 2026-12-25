# Ink & Elsewhere

> *A little space for everything words cannot hold.*

**Ink & Elsewhere** is a serene, minimalist literary web application dedicated to the original poems, prose, quotes, and reflections of **Rohan Sahoo**. Built as a zero-dependency, single-file web edition, it is designed for slow, distraction-free reading on both mobile and desktop screens.

---

## Features

* **Refined Editorial Design**: Warm parchment and deep-ink visual palette set in *Cormorant Garamond* and *Inter*, complemented by a **Night Ink** dark mode toggle for comfortable evening reading.
* **Intuitive Discovery**: Real-time search across titles, lines, and themes, alongside category filter pills (`Poem`, `Quote`, `Prose`, `Reflection`), sorting options, and automatic reading-time estimates.
* **Distraction-Free Reading View**: Dedicated reader modal featuring adjustable typography (`A-` / `A+`), one-click quote copying, and direct shareable permalinks (`#post=<id>`).
* **Print & PDF Support**: Custom `@media print` layouts enabling readers to save either an individual piece or the complete anthology as a cleanly formatted PDF.
* **Live Anthology Updates**: Connects in strictly read-only mode to Cloud Firestore so newly released works and site notes appear automatically without requiring a page redeploy.

---

## Publishing on GitHub Pages

1. Place the public reader file in the root of this repository and rename it to `index.html`.
2. Configure your public read-only Firebase credentials inside the `FIREBASE_CONFIG` block (optional, for live cloud-synced works).
3. In your GitHub repository, navigate to **Settings → Pages**.
4. Under **Build and deployment**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
5. Your public anthology will be live at `https://<your-username>.github.io/<repository-name>/`.

---

## Tech Stack

* **Markup & Styling**: Semantic HTML5, Vanilla CSS3 (Custom Properties, CSS Grid, Responsive Media Queries, `@media print`)
* **Scripting**: Vanilla JavaScript (ES6+ Modules)
* **Typography**: Cormorant Garamond & Inter
* **Data Layer**: Firebase Cloud Firestore (Read-Only Client SDK)

---

## Author & Rights

* **Writing & Concept**: Rohan Sahoo © 2026
* **Instagram**: [@_iwriteyou](https://www.instagram.com/_iwriteyou/)

All poems, quotes, prose, and reflections published on this site are original works and remain the exclusive intellectual property of the author.
