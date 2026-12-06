# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 06 Dec 2026, 12:25:58 PM UAE<br><sub>Sun 06 Dec 2026, 8:25:58 AM UTC</sub> | phone app redesign in brand colours, dark theme removed | v1.2.20 | [`dd580aa`](https://github.com/jerrin-v/x-job/commit/dd580aa87ff42ea38f4414fa056c6c0e980b3acc) |
| Sun 06 Dec 2026, 2:02:50 AM UAE<br><sub>Sat 05 Dec 2026, 10:02:50 PM UTC</sub> | clear Sync status with steps and Stop, search clear buttons | v1.2.0 | [`6eeecfc`](https://github.com/jerrin-v/x-job/commit/6eeecfcca1b3c50a83c6d965f3da4d4cde6b9403) |
| Sun 06 Dec 2026, 1:23:50 AM UAE<br><sub>Sat 05 Dec 2026, 9:23:50 PM UTC</sub> | number fields save again | v1.1.98 | [`7cd668b`](https://github.com/jerrin-v/x-job/commit/7cd668b18c9c38b0e958ad048a3926a712fa9e40) |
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
