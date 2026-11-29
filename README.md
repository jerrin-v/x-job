# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 29 Nov 2026, 2:45:24 PM UAE<br><sub>Sun 29 Nov 2026, 10:45:24 AM UTC</sub> | Phone tab bar with all six lists, Settings menu with icons, phone content back, white outlined filter fields, Barlow up to SemiBold, footer pinned | v1.0.110 | [`886b7db`](https://github.com/jerrin-v/x-job/commit/886b7db4c1792bdbdd7503bca25b791f58ebe18e) |
| Sun 29 Nov 2026, 10:58:21 AM UAE<br><sub>Sun 29 Nov 2026, 6:58:21 AM UTC</sub> | phone layout: bottom tab bar, slim header, compact role cards, filter and details sheets, Settings as a list, salary table fix | v1.0.98 | [`228eccc`](https://github.com/jerrin-v/x-job/commit/228ecccefe5459f0d6ed2421022a7d22a0635576) |
| Sun 29 Nov 2026, 10:03:47 AM UAE<br><sub>Sun 29 Nov 2026, 6:03:47 AM UTC</sub> | Salary page (in-hand and take-home calculator, 28 countries, PDF in Barlow), Delete roles in Settings, narrower warning pop-ups | v1.0.97 | [`b9e5e8c`](https://github.com/jerrin-v/x-job/commit/b9e5e8c1eede26f4d01de6b4c8a8555f4be34c0a) |
<!-- latest-updates:end -->

Restore point: **v1.0.44** is kept as it was on the branch `restore-v1.0.44`.

## Open it

1. **Open the website** above in Chrome, Edge, Firefox or Safari and sign in.
2. **Pick a role**, open the employer's page with View job and apply there.
3. **Mark it applied** and it moves to History.

## Update it

1. **Ask Claude for the change.** The version goes up by 1 in the last place (v1.0.1 → v1.0.2 → …).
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
