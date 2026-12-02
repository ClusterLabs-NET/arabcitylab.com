# arabcitylabs.com

Landing page for Arab City Lab — مختبر المدينة العربية.
Plain HTML + CSS. No framework, no build step, no backend.

## Files

| File | Purpose |
|---|---|
| `index.html` | Bilingual landing page |
| `style.css` | Identity: Paper White #F7F6F2, Carbon Black #161616, Cartographic Blue #247DB3, Graphite Grey #858585, Futura + Noto Naskh Arabic |
| `favicon.svg` | Browser icon (ACL_FAVICON.svg from Visual-Identity/SVG) |
| `logo.png` | Horizontal bilingual logo, transparent background |
| `CNAME` | Tells GitHub Pages to serve the site on arabcitylabs.com |
| `robots.txt`, `sitemap.xml` | Search engines |

## Publish (GitHub Pages, free)

1. Create a **public** repository on GitHub, e.g. `arabcitylab/arabcitylabs.com`.
2. Upload all files in this folder to the repository root (Add file → Upload files → Commit).
3. Repository **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)` → Save.
4. At your domain registrar's DNS, add:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` record for `www` → `<your-github-username>.github.io`
   - Remove any other `A`/`AAAA` records on `@` (parking pages etc.).
5. Back in **Settings → Pages**, confirm the custom domain shows `arabcitylabs.com`, wait for the DNS check, then tick **Enforce HTTPS** (can take up to 24 h to become available).

## Updating

Edit a file on GitHub (or push from your machine) → the site redeploys in about a minute.

## Before launch

- [ ] Make sure `info@arabcitylabs.com` receives mail (email forwarding at the registrar or Cloudflare Email Routing)
- [ ] Optional: Futura webfont licence → self-host in `/fonts` and drop the Jost fallback

## Later

When there are real sections (Research, Atlas, Publications…), move to a static site generator such as Astro in this same repository. Hosting can stay on GitHub Pages or move to Cloudflare Pages by connecting this repo — the domain and content stay yours either way.
