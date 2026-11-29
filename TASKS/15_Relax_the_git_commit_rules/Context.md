# LLM Agent Context Log

Sessions of 2026-11-28 (transcript
`~/.claude_transcripts/2026-11-28_10:47_aicontexts.md`, issues
#1-#54) and 2026-11-29 (`2026-11-29_06:17_aicontexts.md`, #55-#67).

## Done

* `R.vcr` (`rule_sources/Version_Control_Rules.md`) is now mostly
  pseudo Python.  `commit_point(proposer)`: either side proposes;
  Claude proposes only when `commit_blockers()` is empty; then
  Context.md upkeep, `hg_checkpoint()`, `git add -A`, unstage
  `files_left_out()`, draft message with `Co-Authored-By:`; user
  answers no / mine / yes; then `git push` if a remote exists.
* `left_out()`: a new file that is binary, over 50K, or named like a
  secret stays out of `hg` and `git` until the user names it.
  `untracked/` is ignored by both repos.  Committed 401fff4, fd521b5.
* 2026-11-29: the user decided to change only `R.vcr` from now on;
  the hooks plan (`aic r screen`, old #S2) was dropped.  Added
  `GROWTH_LIMIT` (2 MB), `repo_size()` and `undo_if_too_big()`: every
  hg checkpoint and git commit is measured before and after; over
  the limit it is undone (`git reset --soft HEAD~1`; `hg rollback`,
  tested on hg 7.2: it removes the data, `hg strip` keeps a backup
  bundle) and not pushed.  The limit comes from `scraftcam`'s
  history: largest git commit 713K (renames and cleanups touching
  70-95 files; growth follows files touched, not lines), p99 453K;
  hg largest 497K, p99 28K.  Accepted: `git gc --auto` during a
  commit can hide growth (rare).  Measuring scripts were in the
  session scratchpad (`git_growth.sh`, `hg_growth.py`).

## Remaining plan

* Copy the new `R.vcr` into the other projects that use it:
  `ezpkg`, `solidcraft` (source `../aicontexts/rule_sources/...`),
  `scraftcam`, `scraftpybind` (source `../aicontexts/RULES/...`),
  `catxtract`, `scraftlinuxcnc` (source `../scraftcnc/...`, which is
  gone: they need a working source).  `aic` will do this
  automatically later; by hand for now.
* `solidcraft`: move the untracked 187 MB AppImage to `untracked/`.
* #19: watch the new rule work in a fresh session.
