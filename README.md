# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Sun 06 Dec 2026, 8:25:06 PM UAE<br><sub>Sun 06 Dec 2026, 4:25:06 PM UTC</sub> | phone number fields, switch rows and Time list, 40px main buttons, no Saved tag | v1.2.39 | [`3060be2`](https://github.com/jerrin-v/x-job/commit/3060be25aed4dd8d19ab2ba7d1618942615efcfa) |
| Sun 06 Dec 2026, 6:49:25 PM UAE<br><sub>Sun 06 Dec 2026, 2:49:25 PM UTC</sub> | Settings at the top right, status pill at the end of the tabs row, equal 24px spacing at the top on tablet and desktop | v1.2.38 | [`e6780e8`](https://github.com/jerrin-v/x-job/commit/e6780e8d4aeddec1121648c3bb65f81aa44c679d) |
| Sun 06 Dec 2026, 6:37:01 PM UAE<br><sub>Sun 06 Dec 2026, 2:37:01 PM UTC</sub> | centred search icon, fully rounded controls and round icon buttons everywhere, phone button alignment and even spacing | v1.2.37 | [`26c46f7`](https://github.com/jerrin-v/x-job/commit/26c46f7b0a7653a9806374fbb8b071a5877545fc) |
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
