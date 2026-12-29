# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Tue 29 Dec 2026, 5:41:36 PM UAE<br><sub>Tue 29 Dec 2026, 1:41:36 PM UTC</sub> | same filters and functions on every list | v1.3.87 | [`b1eff6a`](https://github.com/jerrin-v/x-job/commit/b1eff6a9140d7ef0b77ce9f8ed6a63753de236c1) |
| Tue 29 Dec 2026, 4:30:25 PM UAE<br><sub>Tue 29 Dec 2026, 12:30:25 PM UTC</sub> | scroll bars stay inside rounded corners | v1.3.85 | [`946e5c5`](https://github.com/jerrin-v/x-job/commit/946e5c5dd4af37b9978a5c5d62d2dcf306289ade) |
| Tue 29 Dec 2026, 10:29:57 AM UAE<br><sub>Tue 29 Dec 2026, 6:29:57 AM UTC</sub> | Added on filter, smaller filter buttons, Safe Mode and Deep Mode in Sync | v1.3.84 | [`0f0b84c`](https://github.com/jerrin-v/x-job/commit/0f0b84c81a8844b45a9cd511f972a84d7354e10b) |
<!-- latest-updates:end -->

Restore points:
- **v1.2.58** (commit `85c4b1e`, in the owner's offline full-history backup of 26 Dec 2026), the last version before the website and claude.ai shared one database. To go back to it, see [RESTORE.md](RESTORE.md#go-back-to-v1258).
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
