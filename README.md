# Animus theme registry

This repository hosts the reviewed theme catalog for **Animus → Settings → Themes → Community catalog**.

## Submit or update a theme

1. Choose a stable lowercase ID. Include both appearances and the license and attribution for any bundled assets.
2. Edit the theme source files externally and package them as described in [Theme packs](THEMES.md). Install the ZIP through **Settings → Themes → Import ZIP** and check the library, editor and reader in both appearances.
3. Publish the ZIP as an asset on a versioned public GitHub release. Upload a new asset for each version and keep older releases available.
4. Open a pull request updating `catalog.json`. Include the release page (`release`), direct ZIP asset URL (`download`), lowercase SHA-256 (`sha256`), license and PNG or WebP preview. Follow the [Amber Desk entry](catalog.json) for the other fields. Match the ZIP manifest's ID, name, author, version and license.

Maintainers check the ZIP contents, licenses, preview and checksum before merging. Animus installs or updates only after the user confirms.

[Amber Desk sample release](https://github.com/AuraBit/animus-theme-registry/releases/tag/amber-desk-v1.0.1)
