# HelpRV project wiki

HelpRV ([helprv.com](https://helprv.com)) is a knowledge base of practical information on RVs and the RV lifestyle, written for RV owners. It is owned by Richards Ventures, Inc.

The site is a static [Hugo](https://gohugo.io/) site built on the [Lotus Docs](https://lotusdocs.dev/) theme. It is hosted on Cloudflare Workers and deployed by GitHub Actions from three branches, one per environment.

This wiki is for the people who build and maintain the site. Content for readers lives in the site itself.

## At a glance

| | |
| --- | --- |
| Source repo | [Darin-RVI/HelpRV](https://github.com/Darin-RVI/HelpRV) |
| Generator | Hugo extended 0.166.0 (minimum 0.140) with Hugo Modules |
| Theme | Lotus Docs v0.3.0 and Bootstrap SCSS v5 |
| Hosting | Cloudflare Workers static assets, one Worker per environment |
| DNS | Cloudflare; the domain is registered at Dynu |
| CI/CD | GitHub Actions, `.github/workflows/deploy.yml` |

| Environment | Branch | URL |
| --- | --- | --- |
| Development | `development` | <https://dev.helprv.com> |
| Test | `test` | <https://test.helprv.com> |
| Production | `release` | <https://helprv.com> |

## Pages

- [Architecture](Architecture): how the pieces fit together, and the layout of the repo
- [Environments and Deployment](Environments-and-Deployment): branches, the pipeline, promoting changes and rolling back
- [Cloudflare and DNS](Cloudflare-and-DNS): the domain, DNS records, redirects and Workers
- [Local Development](Local-Development): setting up a machine, building and previewing
- [Content Guide](Content-Guide): writing and organizing help pages
