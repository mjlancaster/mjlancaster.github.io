# Mark J. Lancaster: portfolio

Personal portfolio site, served with GitHub Pages.

## Layout

```
index.html        the whole site (HTML + CSS in one file)
Lancaster_CV.pdf  CV linked from the header
reports/          project write-ups (PDF)
img/              project thumbnails and piano-robot photos
.nojekyll         tells GitHub Pages to serve files as-is
```

## Publishing

1. Create a repository named `<your-github-username>.github.io` (for example `mjlancaster.github.io`).
   The site will live at `https://<your-github-username>.github.io`.
2. Upload everything in this folder to the repository root (drag-and-drop on github.com works).
3. In the repository, open **Settings → Pages**, set **Source** to "Deploy from a branch",
   pick `main` and `/ (root)`, and save. The site is live within a minute or two.

## Updating

- **New CV:** replace `Lancaster_CV.pdf`, keeping the same file name.
- **New project:** copy one `<li class="project">` block in `index.html`, change the text,
  thumbnail (`img/`, 4:3) and PDF path (`reports/`). Keep each category newest first.
