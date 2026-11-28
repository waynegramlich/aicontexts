# LLM Agent Context Log

Session of 2026-11-28 (transcript
`~/.claude_transcripts/2026-11-28_10:47_aicontexts.md`).  Issue
numbers in that session ran #1-#54.

## Done

* `R.vcr` (`rule_sources/Version_Control_Rules.md`) is now mostly
  pseudo Python.  `commit_point(proposer)`: either side proposes;
  Claude proposes only when `commit_blockers()` is empty (no half-done
  step, tests and checkers pass); the user is warned about blockers.
  Then Context.md upkeep, `hg_checkpoint()`, `git add -A`, unstage
  `files_left_out()`, draft message with `Co-Authored-By: Claude MODEL
  <noreply@anthropic.com>`; user answers no / mine (user runs `git
  commit`, says when done) / yes; then `git push` if a remote exists
  (upstream, never `--force`).
* `left_out()`: a new file (untracked, not ignored, not a moved tracked
  file) that is binary (NUL in first 8 KB), over 50K, or named like a
  secret (fixed list) goes into neither `hg` nor `git` until the user
  names it.  No ignore patterns accumulate; "no" is not stored, "yes"
  is stored by tracking.  `untracked/` is ignored by both repos (the
  one fixed entry); added to this project's ignore files, as were the
  Emacs `\#*#` and `.#*` entries.  `hg addremove --exclude=path:FILE`
  checked in a scratch repo.
* Committed 401fff4 (first version of `commit_point()`) and pushed.

## Remaining plan

* #S2: Open an `ISSUES` item for hooks (deferred, user's choice to trim
  scope).  Decisions made: an `aic r screen` command (`aic DIR COMMAND`
  form; `aic --option` rejected), always run by a git `pre-commit` and
  an hg `pretxncommit` hook; "I mean it" is `aic r screen --track
  FILE...`, a mark in `.git/` and `.hg/` cleared per repo once
  committed (no environment variable: the user did not agree to one);
  `aic` installs hooks when `R.vcr` is Active and says so, removes its
  own (marker line) when deactivated; respect `core.hooksPath`
  (`git_hooks/` here), never overwrite a foreign hook; hg hook line
  plain (Windows runs it with `cmd`); a missing `aic` is a non-issue
  (all the user's projects use it); no release work for now.
* #S3: commit `aicontexts` through `commit_point("User")`.
* #S4: refresh `R.vcr` in `../ezpkg` and `../solidcraft` and run
  `commit_point()` in each.  Their `aic r ls` runs this session already
  refreshed `R.pcr` (both), `R.gwr` (ezpkg), `Active_Rules.md` and
  `AI_Contexts_Rules.md` (uncommitted in git there).  solidcraft has an
  untracked 187 MB AppImage (should move to `untracked/`); a checkpoint
  that swallowed it was rolled back.
* #19: watch the new rule work in a fresh session.
