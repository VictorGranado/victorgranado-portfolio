# Portfolio site

A static site in plain HTML/CSS. There's no build step for the published files.

```
index.html            Home: intro, projects, experience, skills, contact
projects/*.html       One case-study page per project
assets/css/style.css  All styling (supports light and dark mode)
assets/img/           Images, resized and with metadata stripped
404.html              Not-found page
.nojekyll             Tells GitHub Pages to serve the files as they are
```

## Publish on GitHub Pages with a custom domain

1. Create a public repository, for example `VictorGranado/portfolio`, and push these files to the root of the `main` branch.
2. In the repository, go to **Settings → Pages**. Set **Source** to *Deploy from a branch*, then choose `main` and `/ (root)`.
3. Domain: `victorgranado.com`, registered at Cloudflare. A `CNAME` file containing it is already included.
4. In **Settings → Pages → Custom domain**, enter `victorgranado.com` and save.
5. In Cloudflare (**victorgranado.com → DNS → Records**), create these records, each set to **DNS only** (grey cloud), not Proxied:
   - Apex domain: four `A` records pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`
   - `www`: a `CNAME` record pointing to `victorgranado.github.io`
6. Once DNS has propagated (minutes to a few hours), tick **Enforce HTTPS** in Settings → Pages.

Check these steps against GitHub's current documentation: "Managing a custom domain for your GitHub Pages site".

## Editing

- Every page shares `assets/css/style.css`.
- Search for `TODO(Victor)` to find the spots that are waiting on your data: measurements, photos, and confirmations.
- Before adding a photo, resize it to about 1600 px on the long side and strip its EXIF metadata. Phone photos can contain GPS coordinates.
