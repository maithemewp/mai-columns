# Changelog

## 0.2.3 (12/30/26)
* Changed: [Developers] Updated @wordpress/icons to 21.2.1.
* Fixed: On PHP older than 8.2 the plugin now turns itself off with a notice in the Dashboard, instead of taking the whole site down.

## 0.2.2 (12/11/26)
* Fixed: Mai Columns no longer risks crashing a site when another plugin asks Composer which packages are installed.

## 0.2.1 (12/9/26)
* Fixed: Mai Columns no longer crashes a site that also runs Mai Display Taxonomy. The two plugins had the same Composer autoloader name.

## 0.2.0 (12/9/26)
* Added: Border supports (color/radius/style/width) on both blocks.
* Added: Typography (font-family/weight/style/transform/decoration/letter-spacing + size/line-height), shadow, gradient/heading/button color, and client-navigation supports on both blocks — parity with core/columns. These use the `__experimental*` keys by design; see `docs/block-supports-keys.md` for why and when to flip them.
* Added: Column blockGap renders as the column's content gap (children get the standard flex-layout margin reset — gap is the single spacing source, defaulting to the theme's global block gap).
* Added: Column ordering — per-bucket "Reverse" toggles on the parent and a per-column order value per bucket (visual order only; keyboard/screen reader order unchanged).
* Added: Updates from GitHub tags (Plugin Update Checker 6.0).
* Changed: Build tooling on `@wordpress/scripts` 37.
* Changed: Default column gap follows the theme's global block gap.
* Changed: Fixed-length columns (`300px`, `20rem`) are truly fixed — siblings never squeeze them (they wrap to a new row instead), shrinking only when the container itself is narrower than the fixed size.
* Changed: Rebuilt rendering — the parent block resolves the whole arrangement and passes each column its values. Duplicated blocks, repeated patterns, and nested columns all render correctly, and the editor no longer opens dirty.
* Changed: Width buckets respond to the container (container queries), not the viewport. Labels renamed Desktop/Tablet/Mobile → Wide/Medium/Narrow; boundaries 640/1024px.
* Changed: Editor preview and front-end render share one fixture-locked arrangement resolver.
* Changed: Requires WordPress 7.0+ / PHP 8.2+.
* Fixed: Row composition follows the arrangement, never content — a fill column's wide content (long word, image) no longer forces unintended wraps (min-width: 0 on columns).
* Fixed: A parent's horizontal justify setting no longer bleeds into every column's vertical content alignment (custom-prop inheritance sealed at the column).
* Fixed: Children now receive the full ancestry context (postId etc.) — context-consuming blocks like core/avatar rendered empty inside columns.
* Fixed: Custom tokens can repeat without polluting the options list; fractions/percentages over 100% rejected.
