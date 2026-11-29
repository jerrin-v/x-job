# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 29 Nov 2026, 10:23:55 PM UAE<br><sub>Sun 29 Nov 2026, 6:23:55 PM UTC</sub> | Version numbers renumbered: after 1.0.99 comes 1.1.0 (1.0.100-1.0.116 are now 1.1.0-1.1.16) | v1.1.16 | [`5fe3463`](https://github.com/jerrin-v/x-job/commit/5fe3463019d94858b2c4262131d8f0eccdbc4d50) |
| Sun 29 Nov 2026, 10:05:20 PM UAE<br><sub>Sun 29 Nov 2026, 6:05:20 PM UTC</sub> | Fixed phone card taps hiding roles, bottom sheets on phones, even button sizes, Calculator tab without counts | v1.1.16 | [`c5b1c9d`](https://github.com/jerrin-v/x-job/commit/c5b1c9d8a3075135435085333d0619984b12bb78) |
| Sun 29 Nov 2026, 2:45:24 PM UAE<br><sub>Sun 29 Nov 2026, 10:45:24 AM UTC</sub> | Phone tab bar with all six lists, Settings menu with icons, phone content back, white outlined filter fields, Barlow up to SemiBold, footer pinned | v1.1.10 | [`886b7db`](https://github.com/jerrin-v/x-job/commit/886b7db4c1792bdbdd7503bca25b791f58ebe18e) |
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
