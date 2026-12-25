# Spirals in Biodiversity — Early Prototype

The first working prototype of the **Spirals in Biodiversity** school project. This repo captures the early experiments with layout, animations and gallery design before the project grew into the full multi-page site in [`spiral-in-biodiversity`](https://github.com/KanpachiZaraki/spiral-in-biodiversity).

![Gallery page prototype](docs/screenshots/gallery.webp)

## 🧪 What's in here

| File | What it is |
| --- | --- |
| `index.html` | First text-first draft of the "What is Spiral Biodiversity?" page — explains the idea, with examples from nature (Fibonacci spirals in sunflowers, pinecones, cacti; DNA double helix; snail shells; galaxy arms) |
| `Partice.html` | An alternate draft of the same page loaded with Typed.js, Vanilla-Tilt and AOS experiments |
| `Gallery.html` | Early gallery page with a 3D coverflow-style carousel of spiral cards, each with a category badge and scientific note |
| `css.css` | Experimental custom stylesheet — green forest theme variables, hero styles, a floating/rotating globe, glow and bounce animations, scroll effects |
| `js.js` | Early scroll-reveal helpers using `IntersectionObserver` and `scroll` listeners |
| `*.jpg`, `*.webp` | Early artwork and background images |

## 🛠️ Built with

- **HTML5** and **Tailwind CSS** (CDN)
- **Vanilla JavaScript** — `IntersectionObserver` scroll effects
- **[AOS](https://michalsnik.github.io/aos/) 2.3.1** — scroll animations
- **[Typed.js](https://mattboldt.github.io/typed.js/) 2.0.12** — typewriter effect experiments
- **[Vanilla-Tilt.js](https://micku7zu.github.io/vanilla-tilt.js/) 1.7.0** — 3D card tilt experiments

## 🚀 Run it locally

```bash
xdg-open index.html
# or
python3 -m http.server 8000
```

## 📝 Notes / rough edges

This is an archived prototype, kept for history — the polished version lives in [`spiral-in-biodiversity`](https://github.com/KanpachiZaraki/spiral-in-biodiversity).

- `Gallery.html` references `logo.jfif`, which isn't in the repo, so the navbar logo shows as a broken image.
- `index.html` and `Partice.html` are standalone drafts and don't link `css.css` / `js.js` yet.
- `.gitignore` is a leftover template, not related to this project.

## 👤 Author

**Aryan** ([@KanpachiZaraki](https://github.com/KanpachiZaraki))
