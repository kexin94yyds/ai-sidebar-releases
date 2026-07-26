# AI Sidebar Desktop v1.0.2

Signed and notarized macOS Apple Silicon release.

## Security fixes

- Local sync server now binds to 127.0.0.1 only (previously reachable from the local network)
- Cross-origin requests to the sync server are restricted to browser-extension origins; arbitrary web pages are rejected
- Sync payload names are whitelisted (`history` / `favorites`), closing a path-traversal file write

All v1.0.1 users are encouraged to upgrade.

## Stability

- Split-view browser renderers are now released correctly when views are recreated (memory/process leak)
- Keyboard shortcut handlers are registered once per view, fixing repeated Tab cycling in split view

## Downloads

- `AI-Sidebar-1.0.2-arm64.dmg` — installer
- `AI-Sidebar-1.0.2-arm64.zip` — portable app archive
- `SHA256SUMS.txt` — SHA-256 checksums

Website: https://aibar.xin/
