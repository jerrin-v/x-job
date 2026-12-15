# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Tue 15 Dec 2026, 5:03:20 PM UAE<br><sub>Tue 15 Dec 2026, 1:03:20 PM UTC</sub> | Search Core started without a message, Stop sync reaches Search Core, Hide is now Archive, shorter CV box, plain saved icon | v1.2.80 | [`2b4375d`](https://github.com/jerrin-v/x-job/commit/2b4375deffdb77c129838feaa4fed45cb2f93b20) |
| Tue 15 Dec 2026, 2:17:01 PM UAE<br><sub>Tue 15 Dec 2026, 10:17:01 AM UTC</sub> | one board count everywhere (duplicates shown once), aligned footer buttons, Sync again, dropdowns open beside their field | v1.2.76 | [`daf18c5`](https://github.com/jerrin-v/x-job/commit/daf18c52c9e8ad1e9d0179223969fb0349c83393) |
| Tue 15 Dec 2026, 1:23:39 PM UAE<br><sub>Tue 15 Dec 2026, 9:23:39 AM UTC</sub> | website saves in batches so a Sync is fully saved, small-screen layout fixes, two-button Sync window | v1.2.73 | [`3b6c181`](https://github.com/jerrin-v/x-job/commit/3b6c1815d66745e8f9e6bec6173793379d7d9aac) |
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
