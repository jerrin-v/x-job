# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sat 05 Dec 2026, 6:16:39 PM UAE<br><sub>Sat 05 Dec 2026, 2:16:39 PM UTC</sub> | Jobs back to the website, Workable, Recruitee and Personio in Sync | v1.1.43 | [`fc0f86e`](https://github.com/jerrin-v/x-job/commit/fc0f86e5668b1832f49517ca4647c8db0e6f9fbd) |
| Sat 05 Dec 2026, 5:34:00 PM UAE<br><sub>Sat 05 Dec 2026, 1:34:00 PM UTC</sub> | Sync the claude.ai page from the website | v1.1.41 | [`7e77213`](https://github.com/jerrin-v/x-job/commit/7e772135bb1d8928b51c83f580bb6a50571acf2b) |
| Sat 05 Dec 2026, 5:10:01 PM UAE<br><sub>Sat 05 Dec 2026, 1:10:01 PM UTC</sub> | Job boards split into Added by me and Imported from Excel | v1.1.40 | [`0e50b2e`](https://github.com/jerrin-v/x-job/commit/0e50b2e12ab004f332c7ae0126b81104e8bb5bf5) |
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
