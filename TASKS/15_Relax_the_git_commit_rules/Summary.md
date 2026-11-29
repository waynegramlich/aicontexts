# Summary of `T.rgcr` Relax the git commit rules

`R.vcr` (`rule_sources/Version_Control_Rules.md`) is now mostly pseudo
Python, and Claude may `git commit` and `git push` only through
`commit_point(proposer)`: either side proposes (Claude only when
`commit_blockers()` is empty); the user answers no / mine / yes to
Claude's draft (with its `Co-Authored-By:` trailer); then a push if
there is a remote, never `--force`.  `left_out()` keeps a new file that
is binary, over 50K or named like a secret out of `hg` and `git` until
the user names it; `untracked/` (ignored by both) holds files to keep
unversioned.  `GROWTH_LIMIT` (2 MB, from `scraftcam`'s history: its
largest git commit added 713K, growth following files touched, not
lines; hg's largest 497K) makes `undo_if_too_big()` undo any hg
checkpoint or git commit that grows its repository more (`git reset
--soft HEAD~1`, `hg rollback`; `hg strip` keeps a backup bundle) and
stop the push.  The hooks plan (`aic r screen`) was dropped: the user
changes only `R.vcr` now.  The new rule was copied into `ezpkg`,
`solidcraft`, `scraftcam`, `scraftpybind`, `catxtract` and
`scraftlinuxcnc` (the last two had every rule sourced from the vanished
`../scraftcnc`, now `../aicontexts/rule_sources/`).  Commits 401fff4,
fd521b5, 3dff25d.  `solidcraft` and `catxtract` were not renamed into
`scraftcam`; their code was copied to `scraftpybind` and `scraftcam`,
and both were deleted (2026-11-29, the user's decision).
