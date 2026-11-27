# opticiansnearme

Static near-me site — **Optical Shops Near Me — Find Spectacles & Eye Test Shops Nearby**.

- Live: https://opticiansnearme.pages.dev
- Cloudflare Pages project: `opticiansnearme`
- Sitemap: https://opticiansnearme.pages.dev/sitemap.xml

## Deploy

Static files at the repo root. Two paths:

1. `.github/workflows/deploy.yml` — on push to `main`, needs
   `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID` as repo secrets.
2. **Network bridge** — `net-deploy-queue.yml` in `digipincode-india`
   deploys this repo to the `opticiansnearme` Pages project using that repo's
   secrets. Push `deploy-queue/opticiansnearme.json` there to trigger it.

## Rules

- One repo per site. This repo owns only `opticiansnearme`.
- Never copy another site's data or branding here.
- Keep the host in `sitemap.xml` and `robots.txt` correct.
