# OmAgents brand assets

Versioned source assets for the OmAgents organization profile and repository
social previews.

Everything in this directory uses the OmAgents network mark: a dark navy
rounded square with a mint core and four blue/mint host nodes. The mark is
designed to match the dark homepage and documentation visual system at
[omagents.github.io](https://omagents.github.io).

## Inventory

| Path | Size | Purpose |
| --- | --- | --- |
| `logo/omagents-logo.svg` | Vector | Editable square OmAgents mark |
| `logo/omagents-logo.png` | 1024×1024 | Organization avatar upload |
| `social-preview/omagents.svg` / `.png` | 1280×640 | `omagents/omagents` social preview |
| `social-preview/website.svg` / `.png` | 1280×640 | `omagents/omagents.github.io` social preview |

The SVG files are editable masters. The PNG files are 1× raster exports suited
to the documented GitHub upload constraints (square logo; social preview PNG
under 1 MB, recommended 1280×640).

## Upload targets

GitHub has no API for uploading organization avatars or repository social
preview images. Upload manually through the web UI:

- Organization avatar: <https://github.com/organizations/omagents/settings/profile>
  - Use `logo/omagents-logo.png`.
- Repository social previews: open each repository's **Settings → Social preview → Edit**.
  - <https://github.com/omagents/omagents/settings> → `social-preview/omagents.png`
  - <https://github.com/omagents/omagents.github.io/settings> → `social-preview/website.png`

Uploading to GitHub updates the platform setting; it does not automatically
follow later changes to the files in this repository. Re-upload after replacing
an asset.
