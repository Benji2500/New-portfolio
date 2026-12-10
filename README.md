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

One-time setup required: open [repository Pages settings](https://github.com/Benji2500/New-portfolio/settings/pages), choose **GitHub Actions** under **Build and deployment**, and save. The GitHub connection available to this setup cannot grant itself Pages administration permission, so this setting must be enabled by the repository owner. After that, pushes to `main` deploy automatically using the official GitHub Pages actions.

## What is checked before deployment?

- Required page, stylesheet and JavaScript files exist.
- Local asset references point to files in the repository.
- In-page navigation links point to existing element IDs.
- Duplicate HTML IDs are rejected.

## Before sharing publicly

Please verify that all project descriptions, employer names, dates, locations, article titles and external project URLs accurately describe your work. The portfolio currently includes a note identifying details that need your review.

## Maintenance

There are no third-party runtime packages to update. GitHub Actions handles validation and publishing. Review dependency/action updates periodically and keep your contact details and project links current.
