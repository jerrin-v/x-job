# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Tue 15 Dec 2026, 12:46:20 PM UAE<br><sub>Tue 15 Dec 2026, 8:46:20 AM UTC</sub> | table sorting and visa grouping, applied time stamps, X CashFlow button widths, two-button role footers | v1.2.71 | [`892356b`](https://github.com/jerrin-v/x-job/commit/892356b915041632e5f58b9d53c97001f1439ead) |
| Tue 15 Dec 2026, 11:28:00 AM UAE<br><sub>Tue 15 Dec 2026, 7:28:00 AM UTC</sub> | table view, loading screen, clearer Sync messages, Search Core saves through the claude.ai page | v1.2.68 | [`5d88c2b`](https://github.com/jerrin-v/x-job/commit/5d88c2b07057a6a8dcf552c7c2d49ba48f4e4db6) |
| Tue 15 Dec 2026, 10:02:13 AM UAE<br><sub>Tue 15 Dec 2026, 6:02:13 AM UTC</sub> | claude.ai and the website share one database, live both ways (1.2.59); Sync & Backup spacing and carry-over fix | v1.2.60 | [`0b7b394`](https://github.com/jerrin-v/x-job/commit/0b7b394529fdfcdb694be82f49e5740a32f5dffd) |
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
