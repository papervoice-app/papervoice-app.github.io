# PaperVoice website

Static site for [PaperVoice](https://github.com/papervoice-app/PaperVoice), served by GitHub Pages at https://papervoice-app.github.io/. Plain HTML and CSS, no build step. The only JavaScript is the Copy button on the install page.

Preview locally:

```
python3 -m http.server
```

Then open http://localhost:8000/. Links use root-relative paths, so preview from this folder's root.

Pages: `index.html`, `install/`, `privacy/`, `404.html`. Shared styles are in `assets/site.css`.
