# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 05 Dec 2026, 4:26:58 PM UAE<br><sub>Sat 05 Dec 2026, 12:26:58 PM UTC</sub> | No jump when ticking, countries copied from the website | v1.1.37 | [`f535e6f`](https://github.com/jerrin-v/x-job/commit/f535e6ffb0c1a67ee41f18a8be18f15b26aabc16) |
| Sat 05 Dec 2026, 4:14:17 PM UAE<br><sub>Sat 05 Dec 2026, 12:14:17 PM UTC</sub> | Job boards table, Find job boards, priority places first | v1.1.35 | [`724b793`](https://github.com/jerrin-v/x-job/commit/724b793b970e39c46457acb4d675921c52c8247e) |
| Sat 05 Dec 2026, 2:24:57 PM UAE<br><sub>Sat 05 Dec 2026, 10:24:57 AM UTC</sub> | Country list with ticks and always-shown cities | v1.1.30 | [`b8dadd3`](https://github.com/jerrin-v/x-job/commit/b8dadd31f01fe9a2b786201aa9b6f958b3b5e73d) |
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
