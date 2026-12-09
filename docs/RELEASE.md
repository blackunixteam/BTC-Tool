# Version policy

- The version number changes **only when a release is published** on GitHub.
- After publishing `3.3.26`, every build that is not published is still `3.3.27`, and so on.
- `forks/.versao_publicada` holds the last published version; the build script always uses
  `published + 1 patch`.
- Local builds are never published with the same number as an existing release.

## Release checklist

1. Build with the full checklist (delivery, suite, windows, corpus, tray, visual).
2. Sign `BTC-Watch.exe` (SHA-256 in `SHA256SUMS`).
3. Update `VERSION`, `CHANGELOG.md`, `CHANGELOG.pt-BR.md`, `SHA256SUMS`.
4. Publish the release and remove the previous one so only the current version stays available.
5. Record the published version so the next build increments from it.
