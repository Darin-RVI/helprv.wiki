# Content guide

## Audience and purpose

HelpRV is a reference for **RV owners**: people who own an RV or are about to get one. Readers usually arrive looking for one answer. So:

- Each page should make sense on its own.
- Link to related pages instead of repeating their content.
- Be practical, neutral and accurate. No hype.
- Avoid presenting specs, weights or prices as universal facts. Tell readers to check their actual unit or the manufacturer's figures.

## Where content lives

All help content is under `content/docs/`. Each folder is a section with an `_index.md` that introduces it and lists its pages as cards.

```
content/docs/
├── _index.md
├── getting-started/
│   ├── choosing-your-rv/
│   │   └── rv-types/        # motorized-rvs, towables
│   └── types-of-rving/      # boondocking, full-time, snowbirding, ...
├── living-the-rv-life/
├── rv-maintenance/
├── rv-travel/
└── tips-and-tricks/
```

The sidebar and the section cards are generated from this structure. Adding a page needs no menu change.

## Front matter

Pages use TOML front matter between `+++` lines:

```toml
+++
title = 'Motorized RVs'
description = 'Class A, Class B, and Class C motorhomes compared.'
icon = 'airport_shuttle'
weight = 10
toc = true
card_image = '/images/rv-types/class-a-motorhome-cropped.png'
card_center = true
+++
```

| Field | Required | Notes |
| --- | --- | --- |
| `title` | yes | Title Case |
| `description` | yes | One sentence. Shown on the section's card and in search results. |
| `icon` | yes | A [Material Symbols](https://fonts.google.com/icons) name, shown in the sidebar and on cards |
| `weight` | yes | Order within the section, in steps of 10 (10, 20, 30, ...) |
| `toc` | usually | `true` shows the "On this page" table of contents |
| `card_image` | no | Image on this page's card in the parent section |
| `card_center` | no | `true` centers the card image |

## Writing conventions

- Start headings at `##`, since the page title is the `#` heading. Use sentence case.
- Images: put files in `static/images/<topic>/` and reference them as `/images/<topic>/<file>`:

  ```html
  <img src="/images/rv-types/class-a-motorhome-cropped.png" alt="A Class A motorhome viewed from the front" class="img-fluid rounded mb-3">
  ```

  Always write meaningful `alt` text.
- **Third-party images** (for example from Wikimedia Commons) need a credit line directly below the image, with author, source link and license:

  ```markdown
  *Image: [Author](https://commons.wikimedia.org/wiki/File:...), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
  ```

- Raw HTML is allowed in Markdown, but use Markdown wherever it's enough.
- Tables suit comparisons, such as motorized versus towable.

## Home page

The home page is not Markdown. Its sections (hero, feature grid and so on) come from `data/landing.yaml`. Each section has an `enable` switch and a `weight` that sets its order. Edit the text, buttons and feature items there.

## Before publishing

1. Run `hugo` and confirm it builds with no errors or warnings.
2. Preview with `hugo server` and check the page, its card in the parent section, and the sidebar.
3. Commit to `development` and check dev.helprv.com. Then promote as described in [Environments and Deployment](Environments-and-Deployment#promoting-a-change).
