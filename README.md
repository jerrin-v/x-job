# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 12 Dec 2026, 11:47:58 AM UAE<br><sub>Sat 12 Dec 2026, 7:47:58 AM UTC</sub> | Latest updates table: the three newest versions, earlier pushes kept from before the fresh start | v1.2.54 | [`807d79b`](https://github.com/jerrin-v/x-job/commit/807d79b9acacc3c4a887d20f26da4dd28fec3472) |
| Sat 12 Dec 2026, 11:30:01 AM UAE<br><sub>Sat 12 Dec 2026, 7:30:01 AM UTC</sub> | start fresh in a new repository (older history kept in the backup) | v1.2.54 | [`61625d8`](https://github.com/jerrin-v/x-job/commit/61625d836216690a5f39660151966641a604856c) |
| Fri 11 Dec 2026, 10:40:19 AM UAE<br><sub>Fri 11 Dec 2026, 6:40:19 AM UTC</sub> | tailored CVs use the latest resume from the Resume chat | v1.2.51 | `93e605a` (old repo) |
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
