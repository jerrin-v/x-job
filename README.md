# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Fri 11 Dec 2026, 11:26:55 AM UAE<br><sub>Fri 11 Dec 2026, 7:26:55 AM UTC</sub> | one red button per pop-up, tailored PDFs in the original resume design, uploaded CV and cover letter drive tailoring | v1.2.54 | [`5cb6580`](https://github.com/jerrin-v/x-job/commit/5cb6580f500d30813d50d9c1658295d88edff79a) |
| Fri 11 Dec 2026, 10:40:19 AM UAE<br><sub>Fri 11 Dec 2026, 6:40:19 AM UTC</sub> | tailored CVs use the latest resume from the Resume chat | v1.2.51 | [`93e605a`](https://github.com/jerrin-v/x-job/commit/93e605a931fa176d8b427055a132a79d3bdacf7e) |
| Wed 09 Dec 2026, 10:50:44 AM UAE<br><sub>Wed 09 Dec 2026, 6:50:44 AM UTC</sub> | smaller Sync step icons | v1.2.50 | [`991bd9f`](https://github.com/jerrin-v/x-job/commit/991bd9f442a802d71fe6587091ce9576f970b231) |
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
