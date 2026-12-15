# Contributing

VCF Contacts Viewer is intentionally narrow: it opens `.vcf` files as read-only inspection views.

Useful contributions:

- Better synthetic fixtures for vCard 3.0 or 4.0 edge cases.
- Parser warnings that preserve raw fallback behavior.
- Accessibility and responsive layout improvements.
- Documentation improvements around privacy and import-preflight review.

Out of scope for v0.1:

- Contact management.
- Contact note creation or updates.
- Export or write-back to `.vcf`.
- Click-to-call, mailto, FaceTime, Contacts.app, or external app launch actions.
- Remote image loading or avatar import.
- Clipboard features.

## Local check

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, and the type check. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.

## Releasing

Only the maintainer, or an agent the maintainer asked to release. With the version bump and the `CHANGELOG.md` section merged to `main`:

```bash
./scripts/release-local.sh 0.1.3 --dry-run   # clean clone of main, version and changelog check, ./scripts/check.sh, checksums; nothing tagged or published
./scripts/release-local.sh 0.1.3             # the same, then tag, GitHub release (main.js, manifest.json, styles.css, SHA256SUMS.txt) and ./scripts/check.sh --release
```

This repository has no tag-triggered release workflow in `.github/workflows`, and none is used while GitHub Actions is unavailable on this account. A published release is never replaced; a fix gets a new version.
