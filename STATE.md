# State
Updated: 2026-12-15 by Claude (Opus 5.5), fleet shape pass

## Now
- 0.1.0 is the released version (tag `v0.1.0`, 2026-05-13). develop is ahead of main with `plugin-update-checker` 5.7, a committed `vendor/composer/installed.php`, the `Tested up to 7.2` header, and dev tooling: deployable-guard, `.distignore` and `.gitattributes`, the platform pin and PHPStan. The plugin's own code has not changed since 0.1.0.
- The plugin records `mai_last_active` user meta on sign-in and on a throttled `shutdown`, and shows a sortable, hideable "Last Active" column on the Users screen. `wp mai-last-active backfill` seeds it from session tokens.
- PSR-4 `Mai\LastActive\` maps to `src/`. Moving it to `inc/classes/` is on the fleet's layout backlog, not started.
- PHPStan runs at level 5 with a 4-error baseline (WP-CLI calls and `HOUR_IN_SECONDS`, which the WordPress stubs do not cover).

## Next
1. Release when Mike says so. The shipped `vendor/` changed since 0.1.0 (the update checker and `installed.php`).
2. `plugin-update-checker` 6 and PHPUnit majors are open in the check; those are Mike's calls.

## Blocked / waiting on
- Dependabot alerts are turned off for the repo. Turning them on is Mike's.

## Verify
- `composer test`: 36 tests, run without WordPress through `tests/abspath-shim.php` and the stand-ins in `tests/bootstrap.php`.
- `composer stan` says No errors.
- Run both in a throwaway clone, so the committed production `vendor/` is never touched. Finish any Composer change with `composer install --no-dev`.

## Gotchas
- `vendor/` is committed, production only, with an allowlist in `.gitignore`. A new production package needs its own `!/vendor/<vendor>/` line.
- The timestamp only moves forward. Writes skip WP-Cron, WP-CLI and User Switching requests.
