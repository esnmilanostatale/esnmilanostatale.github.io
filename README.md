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
- Link to the Pages URL, **not** to `raw.githubusercontent.com/.../<branch>/...`. Pages URLs
  survive branch renames; raw URLs don't, and raw is rate-limited and not meant for hotlinking.
- Record the file and its public URL in the asset list when you add it.

### Assets we don't own

`international/` and `italia/` hold **mirrors**. We don't control those brands, so:

- Record where each file came from when adding it, and link the owner's own published source
  instead whenever that is an option — a mirror can go stale without anyone here noticing.
- Mirror only what someone actually needs. This is not a place to reproduce ESN's brand portal.
- Check the current ESN Visual Identity Manual before adding a mark, and don't alter one beyond the
  variants it sanctions.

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
