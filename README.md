# akshatporwal.github.io

Source for my portfolio site: <https://akshatporwal.github.io/>

A single static page with inline CSS and JavaScript. There is no build step.

## Layout

| Path | What it holds |
| --- | --- |
| `index.html` | The whole site |
| `assets/images/` | Profile photo, writing covers and the link preview card |
| `robots.txt`, `sitemap.xml` | Search engine hints |
| `favicon.ico`, `favicon.png` | Browser and search result icon |
| `uploads/` | CV, at `uploads/Akshat_Porwal.pdf` |
| `retired/` | Earlier versions of the site, kept locally and ignored by git |

## Preview

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish

GitHub Pages serves this repository from `main`, so a push to `main` updates the live site.

See [CONTRIBUTING.md](CONTRIBUTING.md) before editing content.
