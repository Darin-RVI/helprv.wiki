# Architecture

HelpRV is a fully static site. Hugo turns Markdown content, data files and templates into plain HTML, CSS, JavaScript and images. Cloudflare serves those files from its edge network. No application server and no database are involved.

## System overview

```mermaid
flowchart LR
    A[Author] -->|git push| GH[GitHub repo<br/>Darin-RVI/HelpRV]
    GH -->|push to development / test / release| GA[GitHub Actions<br/>deploy.yml]
    GA -->|hugo --environment ...| B[Static build<br/>public/]
    B -->|wrangler deploy| W[Cloudflare Workers<br/>helprv-dev · helprv-test · helprv]
    R[Reader] -->|HTTPS| CF[Cloudflare edge<br/>DNS + Redirect Rules]
    CF --> W
```

1. An author commits changes and pushes to one of the three deploy branches.
2. GitHub Actions installs Hugo and Go, builds the site for that branch's environment, and runs Wrangler.
3. Wrangler uploads the build to that environment's Cloudflare Worker. The Worker only serves static assets and runs no custom code.
4. Readers reach the site through Cloudflare. DNS, HTTPS and the `www` and `prd` redirects all happen at Cloudflare before a request reaches a Worker.

See [Environments and Deployment](Environments-and-Deployment) and [Cloudflare and DNS](Cloudflare-and-DNS) for details.

## Build pipeline inside Hugo

```mermaid
flowchart TB
    C[content/docs/**.md] --> H((Hugo))
    D[data/landing.yaml] --> H
    L[layouts/ overrides] --> H
    T[Lotus Docs theme<br/>via Hugo Modules] --> H
    S[assets/css · static/] --> H
    CFG[config/_default + config/&lt;env&gt;] --> H
    H --> P[public/: HTML, CSS, JS, images,<br/>sitemap.xml, robots.txt, search index]
```

- **Theme as a module:** Lotus Docs and Bootstrap SCSS are imported as Hugo Modules (`go.mod` / `go.sum`) instead of being copied into the repo. Hugo downloads them at build time, which is why Go must be installed.
- **Overrides:** files in `layouts/` take precedence over the theme's files at the same path. The repo overrides the base templates, the docs list page, the header, footer, sidebar, page navigation and `<head>`, plus the home page (`layouts/index.html`).
- **Home page:** `layouts/index.html` reads the sections in `data/landing.yaml` and renders each enabled one through a partial in `layouts/partials/landing/` (hero, feature grid, image compare, image and text).
- **Search:** FlexSearch builds a client-side search index at build time. Search runs entirely in the browser.
- **Styling:** `assets/css/custom.css` (loaded by `layouts/partials/head/custom.html`) and `assets/css/docs.css`, minified and fingerprinted by Hugo Pipes.

## Configuration per environment

Hugo's configuration directory layers settings by environment:

```
config/
├── _default/hugo.toml     # everything shared: theme imports, params, menus, markup
├── dev/hugo.toml          # baseURL https://dev.helprv.com/
├── test/hugo.toml         # baseURL https://test.helprv.com/
└── production/hugo.toml   # baseURL https://helprv.com/
```

`hugo --environment <name>` merges `config/<name>/` over `config/_default/`. The environment files hold only what differs, which today is `baseURL` and `enableRobotsTXT`. `hugo server` uses the `development` environment, which has no folder, so local previews use the `_default` settings.

**Search engines:** every environment except `production` is kept out of search results in two ways:

- The theme's `<head>` adds `<meta name="robots" content="noindex">` when `hugo.IsProduction` is false.
- `layouts/robots.txt` returns `Disallow: /` outside production. In production it allows crawling and points to the sitemap.

## Repository layout

```
.
├── .github/workflows/deploy.yml   # CI/CD: build and deploy per branch
├── .claude/settings.json          # shared Claude Code permissions
├── CLAUDE.md                      # project instructions for Claude Code
├── config/                        # Hugo config, layered per environment (see above)
├── content/docs/                  # all help content (see Content Guide)
├── data/landing.yaml              # home page sections
├── layouts/                       # theme overrides, home page, robots.txt
├── assets/css/                    # custom styles (processed by Hugo Pipes)
├── assets/images/logos/           # SVG logo and mark
├── static/                        # copied as-is: favicons, web manifest, images/
├── go.mod, go.sum                 # Hugo Module versions (theme)
├── wrangler.jsonc                 # Cloudflare Worker per environment
├── package.json                   # npm scripts for local build and manual deploy
└── public/, resources/            # generated output: never edit, ignored by git
```

## Design decisions

| Decision | Reason |
| --- | --- |
| Static site, no server | Content changes only when authors publish. Static files are fast, cheap and have almost no attack surface. |
| Cloudflare Workers static assets, not Pages | Cloudflare's recommended path for new static sites. One Worker per environment gives each its own custom domain, version history and rollback. |
| Theme through Hugo Modules | Theme updates are one version bump in `go.mod`, and the repo holds only HelpRV's own files. |
| Separate Hugo environments | Each site builds with correct absolute URLs, sitemap and robots rules for its own domain. |
| `helprv.com` is the one canonical production host | `www` and `prd` redirect with a 301 so search engines see a single copy of each page. |
| No npm dependencies in the repo | The working copy lives on a network share where `npm install` takes hours. Wrangler runs through `npx`, which caches it on the local disk. |
