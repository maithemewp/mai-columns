# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

No tag yet. The header says 0.2.0 and CHANGES.md lists it as unreleased; PUC 6.0 is on `develop`. `develop` carries the fleet "current and consistent" pass: `@wordpress/scripts` 37, `@wordpress/icons` 21, `@dnd-kit/sortable` 10 with `@dnd-kit/core` 6.3, `react-select` 5.10 and a fresh build; the unused `@dnd-kit/modifiers` and `sass` removed; PHPStan at level 5 with a day-one baseline (2 errors); `config.platform.php` pinned to `Requires PHP` 8.2; the fleet exclusion list in `.distignore` and `.gitattributes`; `mai-sites.json` gitignored.

## Next

- Release from the Group B walk of the fleet plan, when Mike approves it.
- `src/components/SelectSortableItem.js` imports `@dnd-kit/utilities`, which is not a direct dependency (it arrives through `@dnd-kit/sortable`). Add it to `dependencies` if Mike agrees.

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
- `tests/e2e/front-end-matrix.mjs` is hard-wired to one local site and a Playwright under `~/node_modules`; it is not part of any automated run.
