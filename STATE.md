# State
Updated: 2026-12-09 by Claude (Opus 5.5)

## Now

0.2.1 gives the Composer autoloader its own name. `composer.json` now has a package name, `maithemewp/mai-columns`, like the fleet's other named plugins, and the autoloader was regenerated once, so Composer named it from that fingerprint: `ComposerAutoloaderInit0c29c39353caec5ead630006c4a69451`. Before, it shared `ComposerAutoloaderInitf732a3962f03f6a00bb7366ebcdfb76e` with Mai Display Taxonomy, because both plugins started from the same one-line `composer.json`, and a site running both stopped with "Cannot redeclare class". Checked by loading both on a local copy. 0.2.1 is merged into `main` and pushed. Its tag waits on Mike.

0.2.0 was the first tagged release (tag `0.2.0`): the rebuilt arrangement resolver, container-query buckets, the new block supports, updates from GitHub tags (PUC 6.0), `@wordpress/scripts` 37 with a fresh build, PHPStan level 5, and the fleet files. `@dnd-kit/utilities` is now a declared dependency (same locked 3.2.2, build byte-identical). Smoke-tested on a local copy before release: a two-column block loaded valid, dragging a Wide size reordered it, and the order held after save and reload with no JS errors. Three staging sites run older develop builds with no server edits; the gitignored `mai-sites.json` lists them for `mai-sites push`.

## Next

- Nothing queued.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-columns` prints only the plugin name, or remaining Dependabot alerts with their reason.
- `php tests/harness/arrangement-resolver.php` (14 pass) and `node --test tests/js/arrangement.test.mjs` (14 pass).
- `composer install && composer stan` reports no errors (in a throwaway copy, so committed `vendor/` stays prod-only).
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- Editor: insert Mai Columns, drag a size in the Lg list by its handle, save and reload. The new order sticks and no block is invalid.

## Gotchas

- `node --test tests/js/` (as README says) fails on Node 22, which treats the folder as a module. Name the file.
- The 10 remaining dev npm advisories (glob, js-yaml, katex, minimatch, smol-toml and their parents) are pinned by `@wordpress/scripts` 37 through markdownlint-cli and npm-packlist. `npm audit fix` cannot clear them; never add `overrides`.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
- Composer names the autoloader from the lock's content hash the first time it writes `vendor/autoload.php`, then keeps that name. The package `name` in `composer.json` keeps the hash unique. Never copy `vendor/` from another plugin, and delete `vendor/autoload.php` before a dump if the name ever needs to change.
- `tests/e2e/front-end-matrix.mjs` is hard-wired to one local site and a Playwright under `~/node_modules`; it is not part of any automated run.
