# MAHI — placeholder site

Single-page placeholder site for MAHI at the University of Wisconsin–Madison.
Static HTML, no build step, no dependencies, no third-party requests.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page — HTML, CSS, and the inline SVG favicon. |
| `img/` | Two full-width bands and five plates. |
| `.nojekyll` | Tells GitHub Pages to serve files as-is instead of running Jekyll. |
| `.claude/launch.json` | Local preview config only. Safe to delete. |
| `README.md` | This file. |

## Deploy to GitHub Pages

1. Create a repository on GitHub and push these files to the **`main`** branch,
   with `index.html` at the repository root.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Set the branch to **`main`** and the folder to **`/ (root)`**, then click **Save**.
5. Wait about a minute, then reload the Settings → Pages screen. The live URL
   appears at the top — `https://<username>.github.io/<repo>/`.

Pushing to `main` afterwards redeploys automatically.

## Before you publish

- **Who's involved** — replace the `[Department, school, or center]` and
  `[Partner organization]` list items with real affiliations. Add or delete
  `<li>` rows as needed.
- **`https://USERNAME.github.io/REPO/`** — appears four times in `<head>`
  (canonical, `og:url`, `og:image`, `twitter:image`). Swap in the real Pages
  URL. The two image tags in particular need an absolute URL or Slack and
  email previews will show no thumbnail.
- **Figure credits** — the images are cropped from internal slide decks and a
  working video. Check that each is cleared for public posting, and that
  `Figures from research at the UW School of Veterinary Medicine.`
  is the attribution you want. The Snapshot Wisconsin frames in particular may
  need a data-source credit of their own.
- **"The kind of work" section** — the section heading, its one-line
  introduction, and the credit line are newly written, not from the source
  copy. The figure captions are drawn from the slide decks. Edit freely.
- **The MAHI mark** — there is a commented-out `<img class="hero-logo">` slot
  in the hero, already styled. Drop the mark in there when it exists, and
  replace the inline SVG favicon in `<head>` at the same time.

## Images

| File | Placement | Source | Shows |
| --- | --- | --- | --- |
| `hero-modalities.jpg` | hero band | six decks/video crops | Six modalities side by side, molecular → population |
| `hero-modalities-narrow.jpg` | hero band, <700px | same tiles | Same six, as a 3 × 2 grid |
| `fig-deer.jpg` | band | Department update | Camera-trap body-condition scoring |
| `fig-deer-narrow.jpg` | band, <700px | derived from `fig-deer.jpg` | Same, stacked 3 + 3 |
| `fig-doggraph.jpg` | plate | `graph_live.mp4`, frame 120 | Facial landmark graph on video |
| `fig-umap.jpg` | plate | Introduction deck | Genome foundation model embedding |
| `fig-splat.jpg` | plate | Department update | Gaussian-splat gross specimen |
| `fig-wsi.jpg` | plate | Introduction deck | Whole-slide attention map |
| `fig-retina.jpg` | plate | Department update | Retinal OCT/SLO pipeline |

All are cropped and re-encoded as progressive JPEG, about 900 KB total. Slide
titles, internal model paths, axis furniture, video letterboxing, and UI chrome
were cropped out. Everything below the hero band is lazy-loaded.

To swap a figure, drop a replacement in at the same path and update the
`width`/`height` attributes and the `alt` text on that `<img>`.

Both bands use `<picture>`: below 700px a six-across strip is an unreadable
sliver, so each swaps to a stacked variant. If you replace `hero-modalities.jpg`
or `fig-deer.jpg`, regenerate the matching `-narrow` file or drop that
`<source>` line.

## Editing notes

- All CSS lives in the `<style>` block in `<head>`. Colors are CSS custom
  properties on `:root` — the accent is `--accent: #C5050C` (UW–Madison
  cardinal). It appears on the 3px strip at the top of the page, the initials
  in the hero title, the acronym above it, the rule above every section
  heading, the figure-caption labels, the contact labels, and all links.
- The hero title carries the four initials in `<span class="ini">`. If the
  wording ever changes, move the spans — the colour is what ties the title to
  the acronym.
- The favicon is an inline SVG data URI on the `<link rel="icon">` tag.
- Content sits in `.wrap` (max 62rem). Prose is separately capped at
  `--measure` (68ch) so lines stay readable while figures and card grids use
  the full width.
- Layout is single-column below 700px. At 700px the plates, affiliations and
  contact block go two-column; at 1000px the focus cards go four-across and
  the affiliations three-across.
- The four side-by-side plates share an `aspect-ratio: 4 / 3` frame with
  `object-fit: contain`, so their captions line up regardless of the source
  image proportions. Each plate's letterbox color is set to match its own
  image background (`.plate-light` white, `.plate-dark` near-black).
- Band captions put their line-length cap on an inner `<span class="cap">`.
  Putting `max-width` on the `figcaption` itself would let `.wrap`'s auto
  margins re-centre the caption independently of the rest of the page.
- To preview locally, open `index.html` in a browser directly. Relative image
  paths work from the filesystem; a server is only needed if you add fetch or
  module scripts.
