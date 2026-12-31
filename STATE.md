# State
Updated: 2026-12-31 by Claude (Opus 5.6), 0.2.1 release

## Now
- 0.2.1 is the released version (tag `v0.2.1`): on PHP older than 8.2 the plugin turns itself off with a notice in the Dashboard.
- `mai_last_active_recorded( $user_id, $timestamp, $source )`, added in 0.2.0, fires after a real sign-in (`login`) or throttled visit (`visit`) writes. The backfill and `touch()` alone never fire it. A client theme uses it to keep Restrict Content Pro's last login current for sign-ins that skip `wp_login`.
- The plugin records `mai_last_active` user meta on sign-in and on a throttled `shutdown`, and shows a sortable, hideable "Last Active" column on the Users screen. `wp mai-last-active backfill` seeds it from session tokens.
- PSR-4 `Mai\LastActive\` maps to `src/`. Moving it to `inc/classes/` is on the fleet's layout backlog, not started.
- PHPStan runs at level 5 with a 4-error baseline (WP-CLI calls and `HOUR_IN_SECONDS`, which the WordPress stubs do not cover).

## Next
Nothing planned. A release is a `Release X.Y.Z` commit on `develop`, a fast-forward of `main`, and an annotated `vX.Y.Z` tag.

## Blocked / waiting on
- Dependabot alerts are turned off for the repo. Turning them on is Mike's.

## Verify
- `composer test`: 40 tests, run without WordPress through `tests/abspath-shim.php` and the stand-ins in `tests/bootstrap.php`.
- `composer stan` says No errors.
- Run both in a throwaway clone, so the committed production `vendor/` is never touched. Finish any Composer change with `composer install --no-dev`.

## Gotchas
- `vendor/` is committed, production only, with an allowlist in `.gitignore`. A new production package needs its own `!/vendor/<vendor>/` line.
- The timestamp only moves forward. Writes skip WP-Cron, WP-CLI and User Switching requests.
