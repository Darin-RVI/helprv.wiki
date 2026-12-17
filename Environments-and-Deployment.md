# Environments and deployment

## Environments

| Environment | Branch | URL | Hugo environment | Wrangler environment | Cloudflare Worker | GitHub Environment |
| --- | --- | --- | --- | --- | --- | --- |
| Development | `development` | <https://dev.helprv.com> | `dev` | `dev` | `helprv-dev` | `dev` |
| Test | `test` | <https://test.helprv.com> | `test` | `test` | `helprv-test` | `test` |
| Production | `release` | <https://helprv.com> | `production` | top level (`--env=""`) | `helprv` | `prd` |

- **Development** is for work in progress. Expect it to change often.
- **Test** is where a set of changes is checked as a whole before release.
- **Production** is the public site. Only promote changes that passed in Test.

Development and Test are hidden from search engines (see [Architecture](Architecture#configuration-per-environment)).

## The pipeline

`.github/workflows/deploy.yml` runs on every push to `development`, `test` or `release`. It can also be started by hand from the **Actions** tab (**Run workflow**) on one of those branches.

Steps:

1. Map the branch to its Hugo and Wrangler environments. Any other branch stops with an error.
2. Check out the repo.
3. Install Go (version from `go.mod`) and Hugo extended (`HUGO_VERSION` in the workflow).
4. Restore the Hugo module cache.
5. Build: `hugo --minify --cleanDestinationDir --environment <env>`.
6. Deploy: `npx -y wrangler@4 deploy --env <env>`. Wrangler uploads only the files that changed and attaches the custom domain to the Worker.

Runs for the same branch are queued, never run in parallel, and never cancelled halfway.

### Secrets

Set these in GitHub under **Settings → Secrets and variables → Actions**, either for the repo or per GitHub Environment:

| Secret | Value |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | A Cloudflare API token from the **Edit Cloudflare Workers** template, limited to the HelpRV account and the `helprv.com` zone |
| `CLOUDFLARE_ACCOUNT_ID` | The Cloudflare account ID (Cloudflare dashboard → Workers & Pages, right-hand panel) |

If the token expires or is revoked, every deploy fails at the **Deploy to Cloudflare** step. Create a new token and update the secret.

### Approval for production

Add yourself as a required reviewer on the `prd` GitHub Environment (**Settings → Environments → prd**). Every production deploy then waits for approval in the Actions tab before it runs.

## Promoting a change

```mermaid
flowchart LR
    F[feature branch<br/>optional] -->|merge / PR| D[development<br/>dev.helprv.com]
    D -->|merge / PR| T[test<br/>test.helprv.com]
    T -->|merge / PR| R[release<br/>helprv.com]
```

1. Commit to `development`, either directly or through a pull request from a feature branch. Check the result on dev.helprv.com.
2. When a set of changes is ready, merge `development` into `test`. Check test.helprv.com.
3. Merge `test` into `release` to publish to helprv.com.

Always promote in this order, so production only receives what Test has already checked. Don't commit directly to `test` or `release`.

## Manual deploy

A machine set up as in [Local Development](Local-Development), and logged in with `npx -y wrangler@4 login`, can deploy without GitHub:

| Command | Deploys to |
| --- | --- |
| `npm run deploy:dev` | dev.helprv.com |
| `npm run deploy:test` | test.helprv.com |
| `npm run deploy:prd` | helprv.com |

Use this only when the pipeline is unavailable. The next push to that branch overwrites the manual deploy.

## Rolling back

Cloudflare keeps earlier versions of each Worker. Either:

- In the Cloudflare dashboard, go to **Workers & Pages → (worker) → Deployments**, and roll back to an earlier version, or
- Run `npx -y wrangler@4 rollback --env <dev|test>` (or `--env=""` for production).

A rollback takes effect within seconds. Afterwards, fix or revert the bad commit on the branch. Otherwise the next deploy brings the problem back.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Workflow fails at **Install Hugo extended** | `HUGO_VERSION` names a release that doesn't exist, or GitHub is unreachable |
| Build fails fetching `github.com/colinwilson/lotusdocs` | Module download failed. Re-run the job. If it persists, check `go.mod` |
| Deploy fails with an authentication error | `CLOUDFLARE_API_TOKEN` is missing, expired or lacks permissions |
| Deploy fails attaching the custom domain | Another DNS record already uses that hostname. Remove it in Cloudflare DNS (see [Cloudflare and DNS](Cloudflare-and-DNS)) |
| Pages link to the wrong domain | The branch built with the wrong Hugo environment, or `baseURL` is wrong in `config/<env>/hugo.toml` |
