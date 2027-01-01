# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Fri 01 Jan 2027, 8:56:48 PM UAE<br><sub>Fri 01 Jan 2027, 4:56:48 PM UTC</sub> | saved changes are never lost, and Settings opens at Profile | v1.3.95 | [`097be28`](https://github.com/jerrin-v/x-job/commit/097be28a993f12038162d2fb9cbe18a7687b375d) |
| Fri 01 Jan 2027, 6:33:37 PM UAE<br><sub>Fri 01 Jan 2027, 2:33:37 PM UTC</sub> | tables fit the screen, with pages and your own items per page; no empty tick column | v1.3.94 | [`55f39ed`](https://github.com/jerrin-v/x-job/commit/55f39ed7b18323915121a92ebdcfa0a38bd7d452) |
| Fri 01 Jan 2027, 4:18:00 PM UAE<br><sub>Fri 01 Jan 2027, 12:18:00 PM UTC</sub> | 3 weeks option for job age | v1.3.90 | [`6011ea7`](https://github.com/jerrin-v/x-job/commit/6011ea7d968f8f69082924a9db9df32162aebfc1) |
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
