# Local development

## Prerequisites

| Tool | Version | Why |
| --- | --- | --- |
| [Hugo](https://gohugo.io/installation/) **extended** | 0.166.0 (minimum 0.140) | Builds the site. The extended edition is needed for the theme's SCSS. |
| [Go](https://go.dev/dl/) | 1.27 or later (see `go.mod`) | Hugo uses it to download the theme modules |
| [Git](https://git-scm.com/) | any recent | Source control |
| [Node.js](https://nodejs.org/) | 22 | Only for running Wrangler (manual deploys and dry runs) |

Check your setup with `hugo version`. The output should include `+extended`.

Keep the local Hugo version the same as `HUGO_VERSION` in `.github/workflows/deploy.yml`. When you upgrade one, upgrade the other.

## Getting the code

```
git clone https://github.com/Darin-RVI/HelpRV.git helprv.com
cd helprv.com
git checkout development
```

The main working copy is at `H:\helprv.com`, a network share (`\\MEDIA01\helprv.com`). This wiki is at `H:\helprv.wiki`.

## Everyday commands

| Command | What it does |
| --- | --- |
| `hugo server` or `npm start` | Live preview at <http://localhost:1313/>, reloading on every save |
| `hugo` | Build once. Use it to check for errors and warnings before committing |
| `npm run build:dev` / `build:test` / `build:prd` | Build exactly as that environment does, into `public/` |
| `npx -y wrangler@4 deploy --dry-run --env dev` | Check the Wrangler config without uploading |
| `hugo mod get -u && hugo mod tidy` | Update the theme modules (then test, and commit `go.mod` / `go.sum`) |

`public/`, `resources/` and `.hugo_build.lock` are generated and ignored by git. Never edit them.

## Network share caveat

`npm install` on the network share takes hours, so the repo has **no npm dependencies**. `package.json` only defines scripts. Wrangler runs through `npx -y wrangler@4`, which keeps a copy in the npm cache on the local disk (`C:`). Don't add packages to `package.json`.

## Working with Claude Code

The repo is set up for Claude Code:

- `CLAUDE.md` describes the project, its commands, environments and content rules. Claude reads it at the start of each session. Update it when the project's conventions change.
- `.claude/settings.json` lets Claude run builds and dry runs without asking, and blocks edits to generated folders. Personal overrides go in `.claude/settings.local.json`, which git ignores.
