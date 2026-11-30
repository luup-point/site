# LUUP. for festival organisers

One static page in Portuguese (PT-PT), Spanish and English, with a language picker and browser-language detection. No build step, no dependencies.

- `index.html`: the whole page. Styles and script are inline.
- `assets/`: all media, fonts and icons. See `assets/README.md` for the file-by-file list and how to swap one (overwrite the file, keep its name).
- `CNAME`: the custom domain, `luuppoint.com`. It must match Settings > Pages > Custom domain. Do not change it.
- `.nojekyll`: tells GitHub Pages to publish the files as they are. Keep it.
- `favicon.ico`: copy of `assets/img/favicon.ico`, at the root because browsers ask for it there.

## Publishing
Settings > Pages > Deploy from a branch, `main` / `(root)`, custom domain `luuppoint.com`, Enforce HTTPS on.
