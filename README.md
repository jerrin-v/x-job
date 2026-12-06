# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 06 Dec 2026, 5:14:15 PM UAE<br><sub>Sun 06 Dec 2026, 1:14:15 PM UTC</sub> | compact phone tab bar, fully rounded controls, table header and scroll bar fixes, shorter clearer text, side-by-side buttons and 24px spacing on phone pages | v1.2.30 | [`c7ca5f5`](https://github.com/jerrin-v/x-job/commit/c7ca5f52a33bb37bb2fef07386a48c240de28709) |
| Sun 06 Dec 2026, 4:28:30 PM UAE<br><sub>Sun 06 Dec 2026, 12:28:30 PM UTC</sub> | phone spacing (24px above and below the top row), no footer on phones, Settings row type, no focus box on tap | v1.2.25 | [`7ebdb0b`](https://github.com/jerrin-v/x-job/commit/7ebdb0bd44693638c459b4fb45af36ab2dbd07bb) |
| Sun 06 Dec 2026, 4:18:28 PM UAE<br><sub>Sun 06 Dec 2026, 12:18:28 PM UTC</sub> | phones back to the web and tablet design with the bottom nav, Settings pages and full pages (no sheets); dark theme in Settings; phone pages no longer close on taps or drags | v1.2.23 | [`d0618e5`](https://github.com/jerrin-v/x-job/commit/d0618e5c11ddcf6ef6919430f9db11bd1f48d22b) |
<!-- latest-updates:end -->

Restore point: **v1.0.44** is kept as it was on the branch `restore-v1.0.44`.

## Open it

1. **Open the website** above in Chrome, Edge, Firefox or Safari and sign in.
2. **Pick a role**, open the employer's page with View job and apply there.
3. **Mark it applied** and it moves to History.

## Update it

1. **Ask Claude for the change.** The version goes up by 1 in the last place, and after .99 the middle number goes up (v1.0.99 → v1.1.0 → … → v1.1.99 → v1.2.0).
2. **Say "Push".** Nothing is pushed here before that.
3. The update shows in the table above, and on the website a minute or two later.

## What's in this repo

- `backup/` — the app, sealed with [age](https://age-encryption.org), and the version it holds.
- `keys/backup-recipient.txt` — the public key the backup is sealed with.
- `tools/` — seals a new version and keeps the table above up to date.
- `.github/workflows/` — publish the website and update the table after every push.

**If the website is ever gone, see [RESTORE.md](RESTORE.md).**

Note: the job list, marks, settings and files live in the owner's own database, not in this repo.

---

© 2026 Jerrin Varghese. All rights reserved — see [LICENSE](LICENSE).
