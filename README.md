# website

The cardboardbox.io website. One static page, no build step.

- `site/` is what gets published: `index.html` and `favicon.svg`.
- `.github/workflows/pages.yml` publishes `site/` to GitHub Pages on every push to `main` that touches it, or when run by hand from the Actions tab.

## Going live

1. Make this repo public (GitHub Pages on a private repo needs a paid plan).
2. Settings > Pages > Source: **GitHub Actions**.
3. Settings > Pages > Custom domain: `cardboardbox.io`, then tick **Enforce HTTPS** once the certificate is issued.
4. At the DNS host (Cloudflare), point the apex `cardboardbox.io` at GitHub Pages with four A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153. Add a `www` CNAME to `cardboardbox-io.github.io`. Keep these records DNS-only (grey cloud) until HTTPS is issued.
5. Optional: verify the domain for Pages in the org settings so no one else can claim it.

## Preview locally

```bash
python3 -m http.server 8080 --directory site
```
