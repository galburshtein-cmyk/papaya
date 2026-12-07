# Papaya — projects

Design work for Papaya Games by Moveo Creative. Each project lives in its own folder and gets its own link.

| Folder | What it is |
| --- | --- |
| `website-redesign/` | The new homepage (`index.html`) and the three game pages (`solitaire-cash.html`, `bingo-cash.html`, `bubble-cash.html`). |
| `mobile-preview/` | The website inside a phone frame, for presenting. On a phone it opens the site full screen. Deep links: `#solitaire`, `#bingo`, `#bubble`. |
| `brand-language/` | The Papaya brand-language reference (colours, type, components, voice). |

`index.html` at the root lists all projects.

## Links (GitHub Pages)

Once Pages is on (Settings → Pages → Deploy from a branch → `main` / root):

- https://galburshtein-cmyk.github.io/papaya/
- https://galburshtein-cmyk.github.io/papaya/website-redesign/
- https://galburshtein-cmyk.github.io/papaya/mobile-preview/
- https://galburshtein-cmyk.github.io/papaya/brand-language/

## Adding a new project

1. Create a folder with a short name, for example `careers-page/`, with an `index.html` inside.
2. Add a row for it in the root `index.html` and in this README.
3. Commit and push. Its link is `https://galburshtein-cmyk.github.io/papaya/<folder>/`.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Notes

- Fonts (Papaya Font, BigNoodleTitling) are embedded in the pages.
- Game links: Solitaire opens play.solitairecash.com; Bingo and Bubble use Papaya's official smart links (the app on a phone, the game site on a computer).
- Numbers on the pages (downloads, ratings, payouts) are placeholders to confirm with Papaya.
