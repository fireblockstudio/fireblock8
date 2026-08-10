# Fire Block 8 — Studio Website

Official static website for **Fire Block 8**, an independent technology studio creating mobile apps and games.

## Pages

- [Home](index.html)
- [Privacy Policy](privacy-policy.html)
- [Terms of Service](terms-of-service.html)

## Stack

- HTML5
- CSS3
- Vanilla JavaScript

No build step, frameworks, or backend.

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
# Python
python -m http.server 8080

# Node
npx serve .
```

Then visit `http://localhost:8080`.

## GitHub Pages

1. Push this repository to GitHub.
2. Settings → Pages → Source: **Deploy from a branch**.
3. Branch: `main` (or `master`), folder: `/` (root).
4. Save and wait for the site to publish.

All asset paths are **relative**, so the site works at:

- `https://<username>.github.io/`
- `https://<username>.github.io/<repo>/`

Update canonical and Open Graph URLs in each HTML file if your published domain differs from the placeholder `https://fireblock8.github.io/`.

## Branding

Logo assets live in `assets/logo/`:

- `logo.png` — full wordmark (icon + FIRE BLOCK)
- `icon.png` — symbol only (header mark)
- `favicon.png` / `favicon-32.png` — browser favicon
- `apple-touch-icon.png` — iOS home screen icon
- `og-image.png` — Open Graph / social preview image

## Contact

[fireblock8.hello@gmail.com](mailto:fireblock8.hello@gmail.com)

## License

© 2026 Fire Block 8. All rights reserved.
