# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 12 Dec 2026, 4:07:09 PM UAE<br><sub>Sat 12 Dec 2026, 12:07:09 PM UTC</sub> | exact-mirror automatic sync (filters and sort, mirror check with self-repair, Sync website now) | v1.2.58 | [`85c4b1e`](https://github.com/jerrin-v/x-job/commit/85c4b1e7f6984e1ddb9ef0c4aeffee555746ac99) |
| Sat 12 Dec 2026, 3:06:22 PM UAE<br><sub>Sat 12 Dec 2026, 11:06:22 AM UTC</sub> | automatic changes-only sync with the website after every Search Core run; every board in the sync file (1.2.56) | v1.2.57 | [`9927c09`](https://github.com/jerrin-v/x-job/commit/9927c09b7aea63c295bfff177863111ce6b96671) |
| Sat 12 Dec 2026, 1:36:26 PM UAE<br><sub>Sat 12 Dec 2026, 9:36:26 AM UTC</sub> | every job board is read on every Sync, new boards first | v1.2.55 | [`2846954`](https://github.com/jerrin-v/x-job/commit/28469548f2e6bedd35f8f6aa1d8e9879792b7b12) |
<!-- latest-updates:end -->

Restore points:
- **v1.2.58** (commit [`85c4b1e`](https://github.com/jerrin-v/x-job/commit/85c4b1e7f6984e1ddb9ef0c4aeffee555746ac99)), the last version before the website and claude.ai shared one database. To go back to it, see [RESTORE.md](RESTORE.md#go-back-to-v1258).
- **v1.0.44** and every earlier version are kept in the owner's offline backup of the old history.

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
