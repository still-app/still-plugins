# Still Plugin Channel

Official public plugin update channel for [Still](https://github.com/still-app/still) (still-app/still-plugins).

Subscribe in **Still → Plugins → Updates & channels** using this repository's catalog.json raw URL (https://raw.githubusercontent.com/still-app/still-plugins/main/catalog.json). Any standard HTTPS static directory can host third-party channels with the same layout.

The repository contains signed/hashed WebAssembly plugin packages, catalog.json, corresponding plugin/SDK source ([source.zip](source.zip)), and [third-party notices](THIRD_PARTY_NOTICES.txt). It contains no user runtime data, credentials, or wallpaper files. See the [Plugin Catalog](https://still.numolen.com/docs/plugins/catalog/) and [Channels & Sandbox](https://still.numolen.com/docs/plugins/channels-and-security/) docs for details.

## Building from Source

Extract source.zip, install Rust's wasm32-unknown-unknown target, and run python scripts/package_plugins.py inside the extracted source tree. To publish an update, bump both Cargo.toml and plugin.toml versions together, regenerate the source snapshot, and trigger the **Rebuild channel** workflow.

Clients only upgrade installed packages, verify all package SHA-256 checksums, preserve existing configuration, and keep the previous version if validation or schema migration fails.
