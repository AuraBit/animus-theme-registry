# Animus theme registry

This repository hosts the reviewed theme index used by **Animus → Settings → Themes → Community catalog**.

## Submit or update a theme

1. Give the pack a unique lowercase ID and include both appearances and all asset licenses. Use the same ID across releases.
2. Export the ZIP and try installing it locally. Check the appearance in the library, editor, and reader.
3. Publish the ZIP as an asset on a versioned public GitHub release. Leave older release assets available and upload a new asset for each version.
4. Open a pull request to update `catalog.json`. Include a PNG or WebP preview, the license and attribution, the release URL, and the ZIP's lowercase SHA-256. The manifest and catalog entry must agree on ID, name, author, version, and license.

Maintainers check each submission's files, licenses, preview, and checksum before merging. Animus downloads releases only after the user selects a theme and installs or updates it only after confirmation.

The sample below shows the ZIP layout and style roles.

- [Amber Desk sample](https://github.com/YahiaEng/animus-theme-registry/releases/tag/amber-desk-v1.0.1)
- [Theme format](THEMES.md)
