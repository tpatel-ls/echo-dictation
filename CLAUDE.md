# Echo: what the code won't tell you

- To set up a fork, follow `docs/HANDOFF.md`. For local transcription, run `npm run speech:start`
  beside `npm run dev`.
- `npm run check` is everything: desktop, Android and the scan for committed secrets.
  `npm run check:desktop` and `npm run check:android` run one side.
- GPU services stay optional. Fresh settings have to work with only the local `whisper-1` alias.
- This repository is public. `secrets.local.json` is never committed, no file names a personal
  endpoint such as a tailnet host, and packaged builds leave out `secrets.local.json`, user data,
  model caches and recordings.
- The original private history, including any local `private-history` branch, is never pushed here.
- Set `ECHO_USER_DATA` for automated runs. It moves the user data folder and the single-instance
  lock, so the run doesn't disturb the Echo you use every day.
- Commits are authored by the person doing the work. Leave out AI co-author lines and generated
  footers; your tool's own settings can switch them off (`attribution` in Claude Code).
