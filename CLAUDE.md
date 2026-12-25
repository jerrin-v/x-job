# X-Jobs (jerrin-v/x-job) — notes for Claude

Jerrin's private job tracker. This public repo holds the app **only sealed**, like his other repos:
`backup/x-jobs.tar.gz.age` is the whole app folder, sealed with age to `keys/backup-recipient.txt`.
Everything about how the app works, and its version history, is in the notes inside that sealed folder
(`CLAUDE.md` and `REPO-NOTES.md`). Keep this public file short: no app details, no database, storage or table
names, no sign-in details, no secret names, no personal details.

## Working on X-Jobs
1. The private key is Jerrin's, kept outside the repo. A session gets it only from him. Never print it, commit it
   or keep it after the work.
2. Open the backup outside the repo:
   `mkdir -p /home/claude/x-job-src && age -d -i <key file> backup/x-jobs.tar.gz.age | tar -xz -C /home/claude/x-job-src`.
   Read its `CLAUDE.md` and `REPO-NOTES.md` before changing anything.
3. Change and test there (`npm test`), then seal: `sh tools/pack.sh /home/claude/x-job-src` (public key only).
4. Write version notes in the sealed folder's `CLAUDE.md` and `REPO-NOTES.md`, never here.

## Rules
- Push to GitHub only when Jerrin's message says "Push" ("Push it", "Let's push" count).
- Every app update raises the version by 1 in the last place (`version` in `package.json` and `VERSION` in
  `index.html`); after x.y.99 comes x.(y+1).0.
- Never commit an opened app file, a key or a password. `.gitignore` blocks the opened app's paths and `*key*.txt`.
- README: short, in the style of his other repos, no pictures, no feature details, no security details.
  The table lists only versions Jerrin pushed himself.

## When Jerrin says "Push"
1. `git pull --rebase origin main`.
2. Seal the new version and commit `backup/` (with this file if it changed) as `vX.Y.Z: what changed`.
3. `python3 tools/update-log.py`, then commit `README.md` alone as "README: latest updates".
4. Push both commits to `main`, check the Publish site run, then open the website and read the version in the footer.
