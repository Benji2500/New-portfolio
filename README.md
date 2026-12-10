# Benjamin Boma — Portfolio

A responsive, single-page portfolio built with semantic HTML, CSS and lightweight JavaScript.

## No build step required

This site does not require Node.js, npm, React or Vite. The browser loads the HTML, CSS and JavaScript directly.

### Preview in GitHub Codespaces

Run:

```bash
python3 -m http.server 8000
```

Then open the forwarded port 8000.

## Automatic deployment

Every push to `main` runs the portfolio checks and, if they pass, deploys the site to GitHub Pages. Pull requests run the checks without publishing.

After the first successful deployment, the public URL is:

`https://benji2500.github.io/New-portfolio/`

If GitHub Pages has not been enabled for this repository yet, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source. The workflow uses the official GitHub Pages actions and does not need a third-party hosting account.

## What is checked before deployment?

- Required page, stylesheet and JavaScript files exist.
- Local asset references point to files in the repository.
- In-page navigation links point to existing element IDs.
- Duplicate HTML IDs are rejected.

## Before sharing publicly

Please verify that all project descriptions, employer names, dates, locations, article titles and external project URLs accurately describe your work. The portfolio currently includes a note identifying details that need your review.

## Maintenance

There are no third-party runtime packages to update. GitHub Actions handles validation and publishing. Review dependency/action updates periodically and keep your contact details and project links current.
