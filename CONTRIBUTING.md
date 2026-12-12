# Contributing to The Mantel Files

How to add and maintain a package file. The fields, limits and image rules
are in the [README](README.md); this page is the how-to.

A Mantel file is **cosmetic only**: it never changes what gets installed or
how a package is rated. Mantel shows its text as plain text, so don't use
Markdown or HTML.

## Adding a package

1. Add `packages/<pkgname>.json`, named exactly like the package, for
   official and AUR packages alike. For a split package, each package gets
   its own file (for example `jre.json`, `jdk.json` and `jdk-doc.json`).
2. Start from an existing file, for example
   [`packages/hytale-launcher-bin.json`](packages/hytale-launcher-bin.json),
   and keep `"schema": 1`. Every other field is optional, so only add what
   helps.
3. Make sure the file is valid JSON and stays inside the README's limits.
   Mantel cuts text that is too long and drops extra or invalid entries
   without saying so.
4. Open a pull request.

## What to write

- **Be accurate and verifiable.** Read the package's `PKGBUILD`, `.SRCINFO`
  and `.install` scripts as plain text. Never run or source them. Write only
  what you saw there or on the project's own site.
- **`description`** adds to the package's own description (it appears below
  it), so don't repeat it.
- **`warnings`** are for things a user should know before installing, such as
  a build that downloads extra files, a service that runs as root, a license
  that has to be accepted, or a download that isn't checked with a checksum.
  Say what the package does, not what you think of it.
- **`note`** and **`install_note`** are for everything else: first-run steps,
  optional packages, where files end up.
- **`tags`** are short lowercase labels such as `browser` or `aur-helper`.
- **`display_name`** is shown beside the real package name and never replaces
  it.

## Links

`links` are for the project's own pages: its website, source code, license or
documentation. Use `https://`, `github://` or `gitlab://`.

**A link to the package's own AUR page isn't required.** Mantel already shows
the package's page and has a "View on site" button, so leave it out.

## Images

This repo holds no images, only links to them. Both the icon and screenshots
can be:

- `src://path`: a file in the package's own Arch git repo (PNG, JPEG or WebP).
  Open the package's repo and use the path of a file that is there. No hash is
  needed.
- An `https://`, `github://` or `gitlab://` link with a SHA-256 of the file:
  `curl -sL <url> | sha256sum`. Link a tag or commit rather than a branch so
  the file can't change under you.

Check the exact format in the README's [Images](README.md#images) section.

## Maintaining a file

- **Re-check when the package changes.** New sources, a new `.install`
  script, or a different license can make a warning wrong or missing. A stale
  warning is worse than none, so remove what no longer applies.
- **Update hashes when an image changes.** An image whose hash no longer
  matches isn't shown.
- **Keep it small.** The whole file can be 64 KB at most.
- **Remove the file** when the package leaves the AUR or the repos.

## Shipping the file in the package instead

A package's maintainer can instead put a `mantel.json` next to the PKGBUILD,
in the same format. Its `https://` images must be on a host the PKGBUILD or
`.SRCINFO` already uses, and for split packages the per-package entries go
under `"packages"`. See "In a package's own repo" in the README. By default
this repo is read first, and users can change that globally or per package.
