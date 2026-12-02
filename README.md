# cruize-music-actions

Background jobs for Cruize Music, run from a public repository so they use
GitHub's free, unlimited Actions minutes. **There is no application code here**:
each workflow checks out the private code repository into `./code` and runs the
scripts from there.

| Workflow | Runs when | Does |
|---|---|---|
| `transcode` | an upload sends `transcode`; hourly; by hand | makes the streaming renditions |
| `hum-index` | an upload sends `transcode` / `hum-index`; daily; by hand | indexes songs for hum search |
| `lyric-sync` | the website sends `lyric-sync`; by hand | syncs one song's lyrics |
| `lyric-resync` | after `transcode`; daily; by hand | re-times songs on an older lyrics pipeline |
| `drift` | daily; by hand | read-only check that Supabase matches Firestore |
| `keepalive` | monthly | one commit, so GitHub does not switch the schedules off after 60 days |

## Everything printed here is public

Logs and workflow files are readable by anyone. So:

- every workflow sets `PUBLIC_LOGS=1`: the scripts print counts, short id tags
  (`#a1b2c3`) and error *types*, not ids, titles or error text;
- each job's output is piped through `code/scripts/public-logs.js`, which also
  removes URLs, e-mail addresses and long id-like tokens;
- the dispatch payload (lyrics, audio address) is read from the event file inside
  the script, never put in `env:` (a step's env block is printed in its log);
- no artifacts are uploaded (anyone signed in to GitHub can download a public
  repo's artifacts);
- secret values, including the private repo's name, are GitHub secrets and are
  masked.

When adding a step, do not print env, payloads or files, and do not add
`pull_request` / `pull_request_target` workflows.

See `SETUP.md` for the secrets, tokens and settings this repository needs.
