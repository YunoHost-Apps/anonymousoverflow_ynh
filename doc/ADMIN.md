# Admin tips

## Root path only

AnonymousOverflow hardcodes root-relative links, so it must be installed at the root (`/`) of a domain or subdomain. The install script refuses any other path. A dedicated subdomain (for example `overflow.example.com`) is the usual setup.

## Private vs public instance

The instance fetches StackOverflow pages from **your server's IP** and rewrites them. An open-to-visitors instance is effectively a proxy that anyone can use: abuse (scraping, load) will get your server's IP throttled or blocked by StackOverflow. The app is installed private (all users) by default; switch its main permission in the admin panel only if you intend to run a public instance.

## Rate limiting

Upstream has its own per-client-IP rate limiter, based on the `X-Forwarded-For` header set by the nginx config of this package. Do not remove that header, otherwise a single client may appear as the whole instance and get blocked globally.

## 500 errors on question pages

StackOverflow moved its HTML behind a Cloudflare challenge, so the HTML scraper 403s from most servers (upstream issue #175). This package therefore sets `SCRAPER=api` in `/var/www/anonymousoverflow/.env`, fetching through the official StackExchange API (no Cloudflare). Anonymous quota is ~300 calls/day (~75 page loads, 4 calls each); add a free `API_KEY` (uncomment the line in `.env`, key from https://api.stackexchange.com/settings) for ~10,000/day, then `systemctl restart anonymousoverflow`. Known API-mode gap: images hosted directly on stackexchange.com may not render (upstream limitation).

## Footer says an older version

Upstream hardcodes the version string in `config/version.go` and ships releases without bumping it (v1.14.1 displays "Version 1.13.0"). This package fixes it at build time via `patches/main/0001-version-string.patch`; if upstream ever bumps the real string, that patch will print a "Patch ... failed to apply" warning during upgrade — harmless, but delete the patch file in that case.
