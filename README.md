# ESN Milano Statale — asset store

Distribution point for ESN brand assets, served over GitHub Pages so they can be linked from
anywhere. Mostly ESN Milano Statale's own assets, plus mirrors of network-wide ones.

## Layout

One directory per level of the network — nothing but this README and the deploy workflow lives at
the root:

```
milano-statale/     ESN Milano Statale, what this store is mostly for
international/      ESN International, the network as a whole
italia/             ESN Italia, the national organisation
```

A name means the same thing in every directory, so once you know the scope the path is predictable.
Not every scope has every file: add one when it is actually needed, not up front.

## Adding an asset

**Paths are public URLs.** Once a file is published it may be embedded in places nobody here can
see, so:

- **Add — never rename or delete.** To change an asset, add the new file alongside the old one.
- Lowercase-kebab filenames, no spaces, no underscores. Don't put the scope in the filename — the
  directory already carries it.
- Reuse an existing name if one fits, rather than inventing a synonym for it.
- Documents that get revised carry their edition year (`...-2023.pdf`). A new edition is a new file,
  never an overwrite — the old one may still be what someone's link is about.
- Link to the Pages URL, **not** to `raw.githubusercontent.com/.../<branch>/...`. Pages URLs
  survive branch renames; raw URLs don't, and raw is rate-limited and not meant for hotlinking.
- Record the file and its public URL in the asset list when you add it.

### Assets we don't own

`international/` and `italia/` hold **mirrors**. We don't control those brands, so:

- Record where each file came from when adding it, and link the owner's own published source
  instead whenever that is an option — a mirror can go stale without anyone here noticing.
- Mirror only what someone actually needs. This is not a place to reproduce ESN's brand portal.
- Check the [Visual Identity Manual](international/visual-identity-manual-2023.pdf) before adding a
  mark, and don't alter one beyond the variants it sanctions.

## Assets

| Name | What it is |
| --- | --- |
| `logo.png` | full logo — star plus wordmark — in brand colours, for light backgrounds |
| `logo-dark.png` | the same, with a white wordmark, for dark backgrounds |
| `logo-white.png` | the whole logo in white only |
| `logo-black.png` | the whole logo in black only |
| `star.png` | the star mark alone, no wordmark, in brand colours |
| `star-white.png` | the star in white only |
| `star-black.png` | the star in black only |

**`-dark` and `-white` are not the same axis.** `-dark` means *for dark backgrounds* and keeps the
star in full colour — that is the one you want for dark mode. `-white` and `-black` are single-ink
versions for places that can't carry colour at all: one-colour printing, engraving, embroidery,
watermarks, or a busy photo background.

`star.png` needs no `-dark` variant: it is all brand colours with a transparent centre, so it works
on any background.

Every variant is derived from its colour original by recolouring the visible pixels and leaving the
alpha channel untouched, so all of them are pixel-aligned with their source. Derive new ones the
same way rather than re-exporting by hand, or they will drift.

This is the set the Visual Identity Manual sanctions (p. 14, *Secondary Logotypes*): full colour
preferred, black and white as the monochrome alternatives, colour-on-black for dark backgrounds.
Anything outside it — a recoloured star, a two-tone lockup — is off-brand, so don't add one.

### ESN Milano Statale

| File | URL |
| --- | --- |
| `milano-statale/logo.png` | <https://esnmilanostatale.github.io/milano-statale/logo.png> |
| `milano-statale/logo-dark.png` | <https://esnmilanostatale.github.io/milano-statale/logo-dark.png> |
| `milano-statale/logo-white.png` | <https://esnmilanostatale.github.io/milano-statale/logo-white.png> |
| `milano-statale/logo-black.png` | <https://esnmilanostatale.github.io/milano-statale/logo-black.png> |

All 600×334, transparent background.

### ESN International

| File | URL |
| --- | --- |
| `international/star.png` | <https://esnmilanostatale.github.io/international/star.png> |
| `international/star-white.png` | <https://esnmilanostatale.github.io/international/star-white.png> |
| `international/star-black.png` | <https://esnmilanostatale.github.io/international/star-black.png> |
| `international/visual-identity-manual-2023.pdf` | <https://esnmilanostatale.github.io/international/visual-identity-manual-2023.pdf> |

The stars are 2268×2269 with a transparent background. The star carries no section identity, which
is why it lives here rather than under `milano-statale/`.

The manual is ESN International's own brand rulebook — 33 pages, last revised February 2023 — and
governs everything else in this store. It is mirrored here for convenience, not owned by us: the
manual points to the ESN Wiki as the home of the ESN Brand Package, so check there for a newer
edition before treating this copy as current.

## Usage

In Markdown, GitHub picks the right variant automatically:

```markdown
![ESN Milano Statale](https://esnmilanostatale.github.io/milano-statale/logo.png#gh-light-mode-only)
![ESN Milano Statale](https://esnmilanostatale.github.io/milano-statale/logo-dark.png#gh-dark-mode-only)
```

In HTML, use `<picture>`:

```html
<picture>
  <source srcset="https://esnmilanostatale.github.io/milano-statale/logo-dark.png" media="(prefers-color-scheme: dark)">
  <img src="https://esnmilanostatale.github.io/milano-statale/logo.png" alt="ESN Milano Statale">
</picture>
```

## Deployment

Every push to `main` is published by [`.github/workflows/pages.yml`](.github/workflows/pages.yml),
which uploads the repository as-is and deploys it. Nothing is built or transformed — files are
served exactly as committed, so there is no need for a `.nojekyll` marker.

If a change doesn't show up, check the Actions tab: with the workflow build type, a failed or
missing run means the previous deployment simply stays live rather than the site going down.

## History

This repository previously hosted the "Milano Statale Wiki" Jekyll site. That site is obsolete and
is archived, unbuilt, on the [`legacy-wiki`](../../tree/legacy-wiki) branch, with its full history
and all its images intact at their original paths.

URLs pinned to the old `master` branch no longer resolve. The equivalent path on `legacy-wiki`
works — e.g. `.../blob/master/assets/static/x.jpg` → `.../blob/legacy-wiki/assets/static/x.jpg`.
