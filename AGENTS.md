## Project instructions

This project's instructions live in `CLAUDE.md`. Read it first and follow it as if it were
written here: the folder map, the two live sites, the commands, where related files live,
and the working rules.

In short:
- Every change goes through a branch and a pull request, never straight to `main`.
  Merging redeploys flower-spectrum-suite.vercel.app, so nothing merges without Spencer's say-so.
- This repo is **not** flowerspectrum.com (that is `cannacre8ive/the-flower-spectrum`). Leave that one alone
  unless Spencer asks for it by name.
- Never edit `source/`; never invent terpene values, lab results or effects claims.
- Run `npm run check` before opening a pull request. The release steps are in
  `.claude/commands/release-check.md`.
- Never commit `.env.local` or any key.
- At the end of a session, add anything settled to `notes/decisions.md` and update `notes/todo.md`,
  so Claude and Codex sessions share one project memory.
