# The Record

Portfolio for Sukalyan Roy, set as a broadsheet newspaper. Ink on newsprint,
monospace for data, no cards and no shadows.

Hand-written HTML and CSS. No framework, no build step, no npm. About 2 KB of
JavaScript, for a theme toggle and a touch fallback on the portrait. The page
renders completely with JavaScript disabled.

**[`design.md`](design.md) is the source of truth for every visual decision.**
Change a token there before changing it in `css/styles.css`, and read the
*Do's and Don'ts* section before adding anything.

## Layout

```
index.html          the whole site; one page
404.html            error page, same design system
css/styles.css      all styles; tokens at the top mirror design.md
js/main.js          theme toggle + portrait tap fallback
fonts/              self-hosted woff2 subsets (generated - do not hand-edit)
img/                portrait plates, icons, social card
assets/             public CV PDF, copied from ../CV_Versions
scripts/            build and verification tools
design.md           the design system
```

## Scripts

All standard library. Only `fetch_fonts.py` needs anything installed.

| Command | What it does |
|---|---|
| `python3 scripts/check.py` | Structural + design-rule checks. Run before every push. |
| `python3 scripts/check.py --links` | The above, plus resolves every external URL. |
| `python3 scripts/update_writing.py` | Regenerates section 04 from the Hashnode RSS feed. |
| `python3 scripts/update_writing.py --check` | Exits 1 if section 04 is stale. |
| `python3 scripts/fetch_fonts.py` | Rebuilds `fonts/`. Needs `pip install fonttools brotli`. |

`check.py` enforces the rules that are easy to break by accident: no
`box-shadow`, no `border-radius`, no banned fonts, no inline `style=`
attributes, no `display: grid` without `grid-template-columns`, no dead
anchors, no missing local files, and no links that 404.

## Dispatches (section 04)

Regenerated from `https://sukalyanroy.hashnode.dev/rss.xml` by
`.github/workflows/update-writing.yml` on the 1st and 15th of each month, and
committed as static HTML.

This is build-time injection rather than a browser `fetch()` because GitHub
Pages is static and Hashnode sends no CORS header, so a client-side request
from this origin would be blocked. Rendering it server-side also keeps the
posts visible to crawlers and to readers without JavaScript.

If the feed is unreachable, the script exits non-zero and leaves the committed
section untouched - an outage fails the CI job instead of silently blanking
the page.

**Two settings this depends on:**

1. *Settings → Actions → General → Workflow permissions* must be
   **Read and write**, or the push step fails with a 403.
2. GitHub disables scheduled workflows in repositories with no activity for 60
   days. Any commit re-arms the schedule; `workflow_dispatch` always works.

## Deploying

Pushing does **not** deploy on its own. GitHub Pages is off by default for a
project repository and has to be switched on once:

1. Push to `main`.
2. *Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save.*
3. Wait about a minute. The URL 404s until the first build finishes.

The repository must be **public** - Pages on private repositories needs a paid
plan. The URL is unlisted, but it is publicly reachable.

The repository name sets the URL. Named `the-record`, it serves at
`https://sukalyan2003.github.io/the-record/`, which is what the canonical and
Open Graph URLs already point at. A different name means updating those (see
below).

`.nojekyll` is present so Pages serves the files as-is instead of running them
through Jekyll.

To take it down: *Settings → Pages → Source: None*, or delete the repository.
This never affects `sukalyan2003.github.io`, which is a separate repository.

All internal paths are relative, so the site works both at
`sukalyan2003.github.io/the-record/` and at the domain root.

### If this ever replaces the root site

Relative paths will keep working, but four absolute URLs must be updated,
because Open Graph requires absolute image URLs:

- `index.html` - `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`
- `index.html` - `url` and `image` in the JSON-LD block
- `sitemap.xml` - `<loc>`
- `robots.txt` - `Sitemap:`
- `scripts/check.py` - `SELF_URL`

## Assets

The portrait ships as **two halftone plates**, not one image inverted. Dot
density has to track brightness, so the Press (dark) plate is dithered from a
negated source; inverting a single plate with a CSS filter renders the portrait
as a photographic negative. Both are 1-bit transparent files, so the page's own
ink colour shows through.

Each plate ships at 240px and 440px and is selected with `srcset`, because a
1-bit dither downscaled by more than about 2× turns to grey moiré.

The CV in `assets/` is a copy. The canonical source is `master_cv.tex` in the
`CV_Versions` repository; rebuild `public_cv.tex` there and copy the PDF across.
