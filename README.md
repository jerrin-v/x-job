# Jerrin Varghese — X-Jobs (job tracker)

Website: **https://jerrin-v.github.io/x-job/**

X-Jobs is a private job tracker. It lists product design and design system roles, puts employers that sponsor visas first, and keeps a history of applications.

## Latest updates

The last 3 updates pushed here, newest first.

<!-- latest-updates:start -->
| Updated | Change | Version | Commit |
| --- | --- | --- | --- |
| Thu 17 Dec 2026, 10:27:07 AM UAE<br><sub>Thu 17 Dec 2026, 6:27:07 AM UTC</sub> | Edit mode for deleting (Archive, Apply, Delete with Undo), no jump entering Edit, new loading screen with steps, mouse drag for sideways rows, Select and Delete on the right on phones, Leads table fixes | v1.3.29 | [`f37ea44`](https://github.com/jerrin-v/x-job/commit/f37ea44b2b007096150ed6542fba6f5ca819f84d) |
| Wed 16 Dec 2026, 4:41:58 PM UAE<br><sub>Wed 16 Dec 2026, 12:41:58 PM UTC</sub> | Settings as a popup like X CashFlow (Appearance with theme, UI size, tooltips; expand to 80%), X CashFlow type and controls, shorter messages, Backup and Sync redesign, document dot menu, board edit popup, tidy board toolbar, Select and Delete all on the right | v1.3.22 | [`c9f6098`](https://github.com/jerrin-v/x-job/commit/c9f6098345ded29d7d6adc39ffd9ec45bb921b68) |
| Wed 16 Dec 2026, 2:54:13 PM UAE<br><sub>Wed 16 Dec 2026, 10:54:13 AM UTC</sub> | Leads page rebuilt like the other lists (tabs, cards, table sorting, three-tab lead window with copy icons, email editing and filter, Lead Finder window), Backup & Restore with .xjb files and a 21-day reminder, delete on every list and Leads, remembered Cards/Table view, sortable table columns, phone bar Home / Jobs / Leads / Salary / Settings, phone and tablet layout fixes, steady popup heights | v1.3.8 | [`79846e3`](https://github.com/jerrin-v/x-job/commit/79846e324a25a449aa92875fe2bbd3158c57a507) |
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
