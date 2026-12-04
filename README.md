# PassPlay site

[![Static site validation](https://github.com/Nathan-Gomes/passplay-site/actions/workflows/validate.yml/badge.svg)](https://github.com/Nathan-Gomes/passplay-site/actions/workflows/validate.yml)

Public pages for the PassPlay iOS app, available at
[nathan-gomes.github.io/passplay-site](https://nathan-gomes.github.io/passplay-site/):

- `index.html` — Support & Help
- `privacy.html` — Privacy Policy

Served via GitHub Pages.

## Validate locally

Run the dependency-free site check before publishing:

```bash
python3 scripts/check_site.py
```

The check verifies canonical and social metadata, primary headings, accessibility landmarks,
skip links, unique element IDs, and local links. Directory links resolve to `index.html`
before the validator checks any fragment.
