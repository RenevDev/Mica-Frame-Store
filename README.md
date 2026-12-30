# Mica Frame Store

The official GitHub source for **Mica Frame**.

## Structure

- `source.json` — metadata for this source (`name`, `owner`, `description`).
- `apps/*.mica` — all app packages automatically indexed by Mica Frame.

## Adding an app

1. Export a `.mica` file from **Mica Frame Studio** (with **Developer mode** enabled).
2. Place the file inside the `apps/` folder.
3. Push to GitHub; Mica Frame automatically detects changes via SHA-256 hash and offers updates in **Library**.
