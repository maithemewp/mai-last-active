# Changelog

## 0.2.1 (2026-12-31)

- Fixed: On PHP older than 8.2 the plugin now turns itself off with a notice in the Dashboard, instead of taking the whole site down.

## 0.2.0 (2026-12-28)

- Added: [Developers] `mai_last_active_recorded` action, fired with the user ID, the timestamp and `login` or `visit` after a real sign-in or page load moves the last-active time forward. The backfill and throttled requests never fire it.
- Changed: Update plugin-update-checker to 6.0.

## 0.1.0 (2026-05-13)

Initial release.

- Records `mai_last_active` user meta on `wp_login` and on throttled `shutdown` (default 4-hour minimum between writes per user).
- Adds a sortable "Last Active" column to the Users admin screen, hideable via Screen Options.
- Activation hook seeds existing users from their `session_tokens` user meta via chained `wp_schedule_single_event` batches.
- WP-CLI command: `wp mai-last-active backfill [--dry-run]`.
- Filters: `mai_last_active_throttle`, `mai_last_active_should_record`.
- Skips WP-Cron, WP-CLI, and User Switching contexts. Monotonic writes — the timestamp never decreases.
