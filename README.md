# matthewhoyland.com

Personal site of Matthew Hoyland, Product Manager in Denver.

Plain static HTML and CSS, no build step:

- `index.html`: the whole home page
- `styles.css`: all styles
- `404.html`: not-found page
- `headshot.jpg`, `og-image.jpg`: photo and link-preview image
- `Matthew-Hoyland-Resume.pdf`: current resume
- `CNAME`: custom domain for GitHub Pages

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

GitHub Pages serves the site. Publish by pointing Pages at this branch's files (or copying them to the Pages branch).

The previous React version lives in this repo's history on `main` (commit a4f3ce0) if it is ever needed.
