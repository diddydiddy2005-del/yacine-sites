# yacine-sites

Websites by Yacine Daoui — AI automation services.

| Folder | Site | Live URL |
|---|---|---|
| `business/` | Business / services site | https://yacine-automation.daouiyacine170.workers.dev |

Each folder is a Cloudflare Worker (static assets). Cloudflare deploys automatically on every push to `main`.

## Adding a new site
Create a new folder with `wrangler.jsonc` (unique `name`) and a `public/` folder, then push. GitHub Actions deploys it automatically to `https://<name>.daouiyacine170.workers.dev`.

Secrets needed once (Settings → Secrets and variables → Actions): `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.
