# Setting up cruize-music-actions

Do these in order. Nothing here changes the private repo's own workflows until
the last step.

## 1. Create the repository
GitHub → New repository → name `cruize-music-actions`, **Public**, no template.
Then, from this folder:

```bash
git init -b main
git add .
git commit -m "Background jobs for Cruize Music"
git remote add origin https://github.com/<owner>/cruize-music-actions.git
git push -u origin main
```

## 2. Repository settings (Settings → Actions → General)
- Fork pull request workflows from outside collaborators: **Require approval for all outside collaborators**.
- Workflow permissions: **Read repository contents and packages permissions** (the `keepalive` workflow asks for write on its own).
- Settings → Code security: turn on secret scanning and push protection.

## 3. Tokens
| Token | Type | Permissions | Used for |
|---|---|---|---|
| `CODE_READ_TOKEN` | fine-grained PAT, **only** the private code repo | Contents: Read-only | checking the code out into `./code` |
| `GITHUB_DISPATCH_TOKEN` (Vercel) | fine-grained PAT, **only** `cruize-music-actions` | Contents: Read and write | the website's `repository_dispatch` calls |

## 4. Secrets (Settings → Secrets and variables → Actions → New repository secret)
Same names and values as in the private repo, plus two new ones:

- New: `CODE_REPO` (`<owner>/<private repo>`), `CODE_READ_TOKEN`
- `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`, `FIREBASE_SERVICE_ACCOUNT`, `FIRESTORE_DATABASE_ID`
- `SUPABASE_CATALOGUE_URL`, `SUPABASE_CATALOGUE_SERVICE_ROLE_KEY`
- `R2_1_ACCOUNT_ID`, `R2_1_ACCESS_KEY_ID`, `R2_1_SECRET_ACCESS_KEY`, `R2_1_BUCKET`, `R2_1_PUBLIC_BASE_URL`, `R2_1_LEGACY_BASE_URLS`
- `R2_2_ACCOUNT_ID`, `R2_2_ACCESS_KEY_ID`, `R2_2_SECRET_ACCESS_KEY`, `R2_2_BUCKET`, `R2_2_PUBLIC_BASE_URL` (only if used)
- `STREAM_SIGNING_SECRET`, `SENTRY_DSN`, `MODAL_LYRICS_URL`, `MODAL_LYRICS_TOKEN`

Anything stored as a secret is masked wherever it appears in a log.

## 5. Test by hand (Actions tab → workflow → Run workflow)
1. `drift` first (read-only). Its log should show the table and counts only.
2. `transcode` with mode `pending`, limit `1`.
3. `hum-index` with no song id; `lyric-resync` with `dry_run` = true.
4. Open each run's log and read it as a stranger would: no song titles, ids, e-mails, URLs, lyrics. If anything private shows, stop and fix before step 6.

## 6. Switch the website over
In Vercel set `GITHUB_REPO=<owner>/cruize-music-actions` and the new `GITHUB_DISPATCH_TOKEN`, then redeploy. Upload a test song: `transcode` should start here, then `hum-index` and `lyric-resync`.

## 7. Retire the old copies
Keep the private repo's five workflows for a day (both run; the work is idempotent). Then delete `transcode.yml`, `hum-index.yml`, `lyric-sync.yml`, `lyric-resync.yml` and `drift.yml` from the private repo's `.github/workflows/`. `tests`, `rules-tests`, `audit` and `licenses` stay there.

## Known differences from the private versions
- `lyric-resync` also runs daily (the private repo's `push` trigger cannot fire from another repo).
- `transcode` no longer uploads its audit CSV.
- `drift` runs without `--verbose`; run `node scripts/check-drift.js --verbose` locally to see which songs differ.
- Caches start empty here, so the first lyric and hum runs download the models again.
- A song id still appears in the `SONG_ID` env line of the lyric-resync and hum-index logs (ids of public songs are public on the website).
