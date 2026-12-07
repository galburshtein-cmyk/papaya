# Papaya website — redesign prototype

Prototype by Moveo Creative for Papaya Games.

## Folders

| Folder | What it is |
| --- | --- |
| `site/` | The desktop and mobile website: homepage (`index.html`) and the three game pages (`solitaire-cash.html`, `bingo-cash.html`, `bubble-cash.html`). |
| `mobile-preview/` | A presentation link: on a computer it shows the site inside a phone frame with page switching; on a phone it opens the site full screen. Deep links: `#solitaire`, `#bingo`, `#bubble`. |
| `brand-language/` | The Papaya brand-language reference page (colours, type, components, voice). |

## Run locally

```bash
cd site && python3 -m http.server 8000
```

Then open http://localhost:8000 (or `mobile-preview/` the same way).

## Notes

- Fonts (Papaya Font, BigNoodleTitling) are embedded in the pages.
- Game links: Solitaire opens play.solitairecash.com; Bingo and Bubble use Papaya's official smart links (app on a phone, the game site on a computer).
- Numbers on the pages (downloads, ratings, payouts) are placeholders to confirm with Papaya.
