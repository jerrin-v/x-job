# Restore X-Jobs from this backup

The app and its source are in `backup/x-jobs.tar.gz.age`, sealed with [age](https://age-encryption.org).
To open it you need the private key (kept outside this repo). Install age first: `brew install age` on a Mac,
`apt-get install age` on Linux.

## 1. Open it on a computer

```sh
mkdir x-jobs
age -d -i /path/to/private-key.txt backup/x-jobs.tar.gz.age | tar -xz -C x-jobs
```

`x-jobs/index.html` is the page exactly as published on claude.ai. Never commit the opened files back into this repo.

Earlier versions (back to the v1.0.44 restore point) are in the owner's offline backup of this repo's old history: open
the backup file from the version you want in the same way.

## 2. Publish it as a website again

The **Publish site** workflow (`.github/workflows/publish.yml`) opens the backup, builds one page (the sign-in page
with the app inside it) and puts it on GitHub Pages after every push to main, at `https://jerrin-v.github.io/x-job/`.
A new repo or account needs the repository secret named in the workflow first, and one setting, made once:
**Settings → Pages → Build and deployment → Source: GitHub Actions**. Then **Actions → Publish site → Run workflow**,
and put the new address on the `Website:` line at the top of the README and in the repo's About box. The data is not in
this repo: it stays in the owner's own database, and the website's sign-in page has a guide for setting up a new one.

## 3. Rebuild the live app

Publish `index.html` as a new claude.ai artifact with the `db` and `assets` capabilities (`db` rules: read and write
for the owner only). Since v1.2.59 the job list lives in the owner's own database, shared with the website; the page
reaches it through the owner's database connector in Claude (`mcp` capability), and keeps only Search Core's progress
in the artifact's database.

## 4. Change it and seal it again

Open the backup (step 1) in a folder outside this repo, change `index.html`, run `node tests/site-build.test.mjs`, then seal the folder into `backup/` and push:

```sh
sh tools/pack.sh /path/to/x-jobs
```

Sealing needs only the public key in `keys/backup-recipient.txt`.

## Go back to v1.2.58

v1.2.58 is the last version before the website and the claude.ai page shared one database (v1.2.59, 15 Dec 2026).
If the newer version doesn't work, put v1.2.58 back:

1. **Website.** That commit is no longer in this repo: it is in the owner's offline full-history backup of 26 Dec 2026
   (`x-job-full-history.bundle`). Take the sealed app from it and push it; the Publish site workflow puts it live:

   ```sh
   git fetch /path/to/x-job-full-history.bundle main
   git checkout 85c4b1e -- backup/
   git commit -m "Back to v1.2.58"
   git push
   ```

2. **claude.ai page.** Open that backup (step 1 above) and publish its `index.html` over the X-Jobs artifact, or ask
   Claude to bring back the v1.2.58 version of the artifact.
3. **Search Core.** v1.2.58 starts the task named "Search Core (Old)", which still works as before. The new
   "Search Core" can then be paused.
4. **Data.** A copy of all the data from just before the change is kept in the owner's database. Ask Claude to put it
   back if anything was lost, then do one Export on claude.ai and Import on the website.

## Lost the key?

The backup can't be opened without it, so keep a copy of the key file. With a readable copy of the app folder still at
hand, make a new key pair, replace `keys/backup-recipient.txt`, seal the folder again and replace the matching repository
secret.
