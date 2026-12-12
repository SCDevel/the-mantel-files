# The Mantel Files

Cosmetic-only package info and themes for Mantel. Nothing here changes what
gets installed or how a package is rated.

Mantel reads this repo by default
(<https://github.com/SCDevel/the-mantel-files>).

## Layout

```
packages/<pkgname>.json   # official and AUR packages alike
themes/<name>.json        # see Themes below
```

No images are stored here, only links to them.

## Package files

Every field is optional.

| Field | Meaning | Limit |
| --- | --- | --- |
| `schema` | Format version, `1` | |
| `display_name` | Shown beside the real package name | 80 characters |
| `description` | Extended description, shown below the package's own | 500 |
| `note` | Community note | 2000 |
| `warnings` | List of warnings | 10 × 500 |
| `install_note` | Installation note | 2000 |
| `tags` | Short labels | 12 × 30 |
| `links` | `{ "label", "url" }`: `https://`, `github://` or `gitlab://` | 8 |
| `icon` | Image (below) | 2 MB |
| `screenshots` | `{ "file", "sha256", "caption" }` | 8, 6 MB each |

The whole file may be 64 KB. Text is shown as plain text.

## Shortcuts

| Written | Means | Works in |
| --- | --- | --- |
| `github://…` | `https://github.com/…` | images and `links` |
| `gitlab://…` | `https://gitlab.com/…` | images and `links` |
| `src://…` | a file in the package's own Arch git repo | images only |

`github://` and `gitlab://` are plain prefix replacements. An image needs the
address of the file itself, so include the site's raw path:
`github://owner/repo/raw/main/icon.png`,
`gitlab://group/project/-/raw/main/icon.png`.

## Images

- `https://…`, `github://…`, `gitlab://…`: **need a SHA-256** of the file.
- `src://path/to/image`: a file in the package's own Arch git repo, where the
  root is the folder holding the PKGBUILD. No hash needed. Paths use only
  letters, digits and `@ . _ + - /`, and no part may start with a dot.

```json
{
  "icon": { "file": "github://owner/repo/raw/main/icon.png", "sha256": "<64 hex characters>" },
  "screenshots": [{ "file": "src://shot.png", "caption": "Main window" }]
}
```

Get a hash with `curl -sL <https url> | sha256sum`. An image whose hash is
missing or wrong isn't shown (users can allow missing ones in Settings, never
wrong ones), so update the hash whenever the file changes. Linking a tag or
commit instead of a branch keeps it from changing under you.

Images are PNG, JPEG or WebP, up to 16 million pixels. SVG works only as a
linked image in this repo, and not if it loads other files.

## In a package's own repo

A package can ship `mantel.json` next to its PKGBUILD. Its `https://` image
links must be on a host its PKGBUILD or .SRCINFO already uses; `src://` links
always work. For split packages, add entries by package name:

```json
{
  "schema": 1,
  "note": "Applies to every package in this base.",
  "packages": { "foo-docs": { "display_name": "Foo documentation" } }
}
```

A top-level `display_name` applies only to the package named like the base.

## Contributing

Want to add or fix a package? The [contributing guide](CONTRIBUTING.md)
explains how to create and maintain these files. A link to a package's own
AUR page isn't needed.

## Themes

**Mantel doesn't load these yet.** Each file uses the gpui-component theme
format: a named set with a light and a dark variant, described by its
[theme schema](https://github.com/longbridge/gpui-kit/raw/refs/heads/main/.theme-schema.json).
Colors left out fall back to the default theme of the same mode.

| File | Look |
| --- | --- |
| `themes/hearth.json` | warm paper and ember |
| `themes/frost.json` | cool blue |
| `themes/pine.json` | forest green |
