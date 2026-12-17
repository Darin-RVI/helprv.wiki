# Cloudflare and DNS

## Domain

- **Registrar:** Dynu. Renewals and contact details are managed in the Dynu account.
- **DNS:** Cloudflare. At Dynu, the domain's nameservers are set to `cartman.ns.cloudflare.com` and `natasha.ns.cloudflare.com`. The zone became active in Cloudflare on 2026-12-16 (Free plan).

Make all DNS changes in Cloudflare. DNS records entered at Dynu have no effect while the nameservers point to Cloudflare.

## Hostnames

| Hostname | Served by | Notes |
| --- | --- | --- |
| `helprv.com` | Worker `helprv` (custom domain) | Production, canonical host |
| `dev.helprv.com` | Worker `helprv-dev` (custom domain) | Development |
| `test.helprv.com` | Worker `helprv-test` (custom domain) | Test |
| `www.helprv.com` | Redirect Rule | 301 to `https://helprv.com` |
| `prd.helprv.com` | Redirect Rule | 301 to `https://helprv.com` |

Wrangler creates the DNS records for the three custom domains on the first deploy of each environment, as set in `wrangler.jsonc`. Don't create them by hand. Cloudflare refuses to attach a custom domain while another record already uses that hostname.

`www` and `prd` each have a proxied `AAAA` record pointing to `100::`. That address is a placeholder: the record exists only so Cloudflare receives the request and can apply the redirect.

## Redirect Rule

**Rules → Redirect Rules**, rule "www and prd -> helprv.com":

- **When:** hostname is `www.helprv.com` or `prd.helprv.com`
- **Then:** 301 redirect to `concat("https://helprv.com", http.request.uri.path)`, keeping the query string

For example, `https://www.helprv.com/docs/getting-started/?x=1` redirects to `https://helprv.com/docs/getting-started/?x=1`.

## Workers

Each environment is a separate Worker that only serves static assets from the Hugo build. Settings come from `wrangler.jsonc`:

| Setting | Value | Meaning |
| --- | --- | --- |
| `assets.directory` | `./public` | The Hugo output folder is uploaded |
| `assets.not_found_handling` | `404-page` | Unknown paths get the site's `404.html` with status 404 |
| `assets.html_handling` | `auto-trailing-slash` | `/docs/getting-started` and `/docs/getting-started/` both work |
| `workers_dev` | `false` | No `*.workers.dev` address; only the custom domain serves the site |

Change these settings in `wrangler.jsonc`, not in the dashboard. The next deploy overwrites dashboard changes.

## Optional: restrict dev and test

Dev and test are public but hidden from search engines. To limit them to the team, add a **Cloudflare Access** application for `dev.helprv.com` and `test.helprv.com` (Zero Trust → Access → Applications). It's free for small teams, and the site itself needs no changes.

## History

- **2026-10-10:** Worker `helprv` created with Cloudflare's "Hello world" placeholder.
- **2026-12-15:** `helprv.com` added to Cloudflare. Records imported from Dynu: A and AAAA for `helprv.com` and `www` (Dynu parking page). No MX or TXT records were found.
- **2026-12-16:** Nameservers switched at Dynu and the zone activated. Parking records removed. `www` and `prd` placeholder records and the Redirect Rule added.
