# Veyra updates

Finished builds of Veyra, used by the app's built-in updater. No source code lives here.

- `latest.json`: the newest version
- `manifests/<version>.json`: every file of that version with its SHA-256
- `objects/`: file contents, stored by hash and split into parts, so each update only downloads what changed
