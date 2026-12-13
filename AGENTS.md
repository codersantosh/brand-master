# AGENTS.md

Guidance for OpenCode sessions in this repo. Brand Master customizes the
WordPress login page and provides a frontend user dashboard. Settings are
stored in the single `BRAND_MASTER_OPTION_NAME` option via
`brand_master_get_options()` / `brand_master_update_options()` (deep
recursive sanitization with an `unfiltered_html` gate for custom CSS/JS);
`uninstall.php` already handles clean deletion — extend it, don't duplicate.

## Build & verify

- JS/Sass assets build via the npm scripts in `package.json`; keep build
  artifacts generated, not hand-edited.
- Tests: `vendor/bin/phpunit` (PHPUnit suite; fixtures under `tests/`).
  CI (`.github/workflows/ci.yml`) runs lint + tests; `runtime.yml` is a
  reusable workflow_call smoke harness (exact-ref + optional package digest).
- Floors: `Requires at least: 7.0`, `Requires PHP: 8.3` — do not lower in a
  patch. Text domain is the slug `brand-master`.
- Plugin Check: shipped-code errors must be 0. Dev-only files (dotfiles,
  `phpunit.xml.dist`/`phpcs.xml.dist`, `vendor/`, local `deploy/` staging)
  are not shipped — delete local staging leftovers instead of chasing
  dev-tree findings.

## Releasing a version

Bump in: `brand-master.php` (`Version:` header + `BRAND_MASTER_VERSION`),
`package.json` (+ lockfile roots via `npm version X.Y.Z --no-git-tag-version`),
`readme.txt` (`Stable tag:` + top `== Changelog ==` entry, house style
`= X.Y.Z =`), and `readme.md` (`**Version:**` line). `Tested up to` is
readme-only. Keep security changelog entries vague.

Release flow: branch `fix/X.Y.Z-hotfix` → PR → merge to default branch
(`master`) first, then tag `vX.Y.Z` on a default-branch commit. Deploy is
release-triggered: publish a non-prerelease GitHub Release
(`wordpress-org` environment — SVN secrets are **environment-level** in this
repo — plus `v*` tag policy). Dry-runs (`workflow_dispatch`, `ref=<tag>`,
`dry_run=true`) never commit to SVN. **Attach the built ZIP + `.sha256` to
the Release** — the deploy job downloads the asset from the Release.
