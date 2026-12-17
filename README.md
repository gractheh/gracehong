# gracehong — portfolio site

Static site, no build step. GitHub Pages serves it as-is.

```
index.html          the whole page
assets/style.css    styles
assets/fonts/       Archivo (self-hosted, SIL Open Font License)
assets/img/         photos and renders, resized to ≤2000 px
resume.pdf          one-page resume (rendered from the Grace Hong Resume doc)
```

## Edit content
Everything is in `index.html`. Pedalbox revisions are the `<li>` items under `rev-list`; each button's `data-src` is the image it shows.

## Publish on GitHub Pages
1. Push to a repo on your personal account.
2. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Site appears at `https://<username>.github.io/<repo>/` (or `https://<username>.github.io/` if the repo is named `<username>.github.io`).

## Custom domain
1. Buy the domain (Cloudflare Registrar, Porkbun, Namecheap, Squarespace Domains all work).
2. Settings → Pages → Custom domain → enter it. GitHub adds a `CNAME` file to the repo.
3. At the registrar, add DNS records:
   - Apex (`gracehong.com`): four `A` records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: `CNAME` → `<username>.github.io`
4. Wait for DNS (minutes to a few hours), then tick **Enforce HTTPS**.
