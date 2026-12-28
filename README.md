# Peter Bekker – portfolio

Personal website built with plain HTML, CSS and vanilla JavaScript. No frameworks, no build step.

Live: https://forza20.github.io/

## Files

| File | What it holds |
| --- | --- |
| `index.html` | All text and links |
| `style.css` | Layout and colours (theme variables at the top under `:root`) |
| `script.js` | E-mail links and copy button, header border on scroll and footer year |
| `assets/favicon.svg` | Favicon |
| `assets/og-image.png` | Preview image for links shared on LinkedIn, Slack etc. |
| `assets/project_datamodel.pbix` | Download for the data model project. Copied from [power-bi-data-modeling-project](https://github.com/Forza20/power-bi-data-modeling-project); replace it here if the model changes there |

## Making changes

- **Text:** edit `index.html` directly. Sections are marked with `<!-- HERO -->`, `<!-- SELECTED WORK -->` and so on.
- **Links:** GitHub and LinkedIn URLs are in the contact section in `index.html`.
- **E-mail:** change `data-user` and `data-domain` on the `js-email` link in the contact section of `index.html`. The address is assembled in `script.js` so it never appears as plain text in the source.
- **Case numbers:** the scorecard table comes from the published `messy-retail-7919` scorecard in [pipeline-data-warehouse](https://github.com/Forza20/pipeline-data-warehouse). The test counts come from the nightly run in [math-learning-analytics](https://github.com/Forza20/math-learning-analytics). Update both if they change there.
- **Dashboard image:** `assets/math-dashboard.jpg` is a dated screenshot. Change the date in the caption when you replace it.
- **Link previews:** `og:*` and `twitter:*` tags in the `<head>` of `index.html` use `assets/og-image.png` (1200 × 630).
- **Colours:** change the variables at the top of `style.css`. `--accent` is the teal accent colour.

## Visitor stats

Page views are counted with [GoatCounter](https://www.goatcounter.com/) (no cookies, so no consent banner needed). Dashboard: https://forza20.goatcounter.com. The script tag is at the bottom of `index.html`. Visits from localhost are not counted.

## References

Examples of sites I like are kept in `references/`. That folder is local only (in `.gitignore`), because Pages publishes the repo root.

## Running locally

```bash
python -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly also works.

## Deploy

The site is served by GitHub Pages from the `main` branch (root) of the `Forza20.github.io` repo. Push to `main` and the site updates within a minute or two.
