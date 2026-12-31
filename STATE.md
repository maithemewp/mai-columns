# State
Updated: 2026-12-30 by Claude (Opus 5.6)

## Now

0.2.3 is released (tag `0.2.3`): on PHP older than 8.2 the plugin turns itself off with a Dashboard notice instead of a fatal. @wordpress/scripts moved to 38.0.1 and @wordpress/icons to 21.2.1, and only the block.json versions changed in build/.

0.2.2 ships the committed `vendor/composer/installed.php` (fleet decision of 2026-12-10, see the mai-plugin-conventions skill), so `Composer\InstalledVersions` never fails to find its data file when this plugin's copy of the class wins. Released through the mai-plugin-updates gate: audit, fresh build (only the block.json versions changed), tests, PHPStan, guard check, smoke test on a local copy.

0.2.1 gave the Composer autoloader its own name. `composer.json` now has a package name, `maithemewp/mai-columns`, like the fleet's other named plugins, and the autoloader was regenerated once, so Composer named it from that fingerprint: `ComposerAutoloaderInit0c29c39353caec5ead630006c4a69451`. Before, it shared `ComposerAutoloaderInitf732a3962f03f6a00bb7366ebcdfb76e` with Mai Display Taxonomy, because both plugins started from the same one-line `composer.json`, and a site running both stopped with "Cannot redeclare class". Checked by loading both on a local copy. Tagged `0.2.1` without the release gate, and its tag message lost the `## 0.2.1` heading because it was made without `--cleanup=verbatim`.

0.2.0 was the first tagged release (tag `0.2.0`): the rebuilt arrangement resolver, container-query buckets, the new block supports, updates from GitHub tags (PUC 6.0), `@wordpress/scripts` 37 with a fresh build, PHPStan level 5, and the fleet files. `@dnd-kit/utilities` is now a declared dependency (same locked 3.2.2, build byte-identical). Smoke-tested on a local copy before release: a two-column block loaded valid, dragging a Wide size reordered it, and the order held after save and reload with no JS errors. Three staging sites run older develop builds with no server edits; the gitignored `mai-sites.json` lists them for `mai-sites push`.

## Next

- Nothing queued.

## Blocked / waiting on

Nothing.

## Verify

- `php tests/harness/arrangement-resolver.php` (14 pass) and `node --test tests/js/arrangement.test.mjs` (14 pass).
- `composer install && composer stan` reports no errors (in a throwaway copy, so committed `vendor/` stays prod-only).
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- Editor: insert Mai Columns, drag a size in the Lg list by its handle, save and reload. The new order sticks and no block is invalid.

## Gotchas

- `node --test tests/js/` (as README says) fails on Node 22, which treats the folder as a module. Name the file.
- The 16 remaining dev npm advisories (7 Dependabot alerts) are pinned by `@wordpress/scripts` 37.3.0: glob, js-yaml, katex, minimatch and smol-toml through markdownlint-cli and npm-packlist, and css-what through svgo 3 (`@svgr/plugin-svgo` and `postcss-svgo`). npm says "fix available", but `npm audit fix` changes nothing. Never add `overrides`.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json` and `installed.php`. Finish with `composer install --no-dev`, never `dump-autoload --no-dev`, before committing vendor.
- Composer names the autoloader from the lock's content hash the first time it writes `vendor/autoload.php`, then keeps that name. The package `name` in `composer.json` keeps the hash unique. Never copy `vendor/` from another plugin, and delete `vendor/autoload.php` before a dump if the name ever needs to change.
- `tests/e2e/front-end-matrix.mjs` is hard-wired to one local site and a Playwright under `~/node_modules`; it is not part of any automated run.
