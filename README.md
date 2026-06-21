# MCh International CVS Surgery Quiz 2026 — Landing Page

Landing page for the **Magister Chirurgiae International CVS Surgery Quiz 2026**, a two-round
international cardiovascular-surgery quiz for undergraduate medical students representing
India, Malaysia, Kenya, and Ethiopia.

## Stack

Static site — no build step. Plain HTML + CSS with Font Awesome and Google Fonts via CDN.

| File | Purpose |
| --- | --- |
| `index.html` | The landing page (hero, overview + poster, eligibility, 4 nations, round structure, fair play, registration, footer) |
| `style.css` | Shared MCh design system (gold/white theme, components, responsive rules) |
| `cvs.css` | Event-specific additions (poster showcase, nations grid, round cards, timing strip, eligibility callout) |
| `assets/poster.jpeg` | Official event poster |
| `assets/mch_logo.png` | Magister Chirurgiae logo |

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Notes

- **Register** buttons link to the official Google Form: <https://forms.gle/AYecn4Evvw5vWEjh8>
- The hero background image is loaded from Unsplash via CDN.
