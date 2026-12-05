# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 05 Dec 2026, 10:21:00 PM UAE<br><sub>Sat 05 Dec 2026, 6:21:00 PM UTC</sub> | separate AI and No AI board searches, simple status inside its card, stacked finder cards, red stop/close/cancel buttons, 12-hour times, job boards and countries scroll windows, website job list cleanup | v1.1.86 | [`fbcb58a`](https://github.com/jerrin-v/x-job/commit/fbcb58a3e21db1cb3fbf5c0d6de6475f9c9322d6) |
| Sat 05 Dec 2026, 8:29:05 PM UAE<br><sub>Sat 05 Dec 2026, 4:29:05 PM UTC</sub> | board search status and Stop, two finder cards, AI Boards and No AI Boards, website shows only No AI, outline buttons, imports skip existing, Search Core task backup | v1.1.70 | [`9f39c0c`](https://github.com/jerrin-v/x-job/commit/9f39c0c049f8f34ba5a52235493843ce4dd01918) |
| Sat 05 Dec 2026, 7:54:29 PM UAE<br><sub>Sat 05 Dec 2026, 3:54:29 PM UTC</sub> | No AI boards finder and Excel, No AI import, Transfer import overwrites exactly | v1.1.64 | [`082875e`](https://github.com/jerrin-v/x-job/commit/082875e6a64cae7012506b0b2d217a075141d689) |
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
