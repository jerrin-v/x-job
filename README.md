# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Wed 23 Dec 2026, 4:25:55 PM UAE<br><sub>Wed 23 Dec 2026, 12:25:55 PM UTC</sub> | search clear icon centred; Leads search gets a clear icon | v1.3.62 | [`02e3fc0`](https://github.com/jerrin-v/x-job/commit/02e3fc098bb665f2545229e6f443bd9fe7741aa2) |
| Mon 21 Dec 2026, 9:33:07 AM UAE<br><sub>Mon 21 Dec 2026, 5:33:07 AM UTC</sub> | Search Core results always reach the job list (small saves, retries, results kept until saved) | v1.3.61 | [`6166684`](https://github.com/jerrin-v/x-job/commit/61666847883a52f72e16f80595d3e93fde4159cd) |
| Sun 20 Dec 2026, 2:38:49 AM UAE<br><sub>Sat 19 Dec 2026, 10:38:49 PM UTC</sub> | Settings spacing, headings and UI size tiles as X CashFlow and X Vault; phone dropdown padding | v1.3.60 | [`41c1e25`](https://github.com/jerrin-v/x-job/commit/41c1e25f88d3bc8b9af227fcbc6445d9965faa17) |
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
