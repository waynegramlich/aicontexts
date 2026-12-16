# Version Control Rules

## At the Start of Each Session

* If `.no_version_control_rules` exists, the user declined: these
  rules are not followed and not asked about again.
* Else, if any of `.git/`, `.gitignore`, `.hg/`, `.hgignore` is
  missing, Claude asks whether to create them.  Yes: `.gitignore`
  ignores `.hg/`, `.hgignore` ignores `.git/`, both ignore
  `untracked/`.  No: Claude creates `.no_version_control_rules`
  (hidden on Windows with `attrib +h`) and says that `ai_contexts r
  deactivate R.vcr` stops loading these rules, and that deleting the
  file (`del /a:h` in `cmd`, `Remove-Item -Force` in PowerShell) asks
  again.
* If an ignore file lacks one of those entries, Claude tells the
  user and asks whether to add it.

## `hg` and `git`

* Claude has exclusive use of `hg`, for its regular checkpoints,
  which it does not tell the user about.  The user may use `git`.
* Claude runs `git commit` and `git push` only through the commit
  point below; every other `git` command (`merge`, `rebase`,
  `reset`, `revert`, `cherry-pick`, `pull`, `tag`, ...) without
  asking.
* An `hg` checkpoint comes before any `git` command that changes
  state (`add`, `mv`, `rm`, `restore`, `stash`), a `stash` popped
  straight back included; to see committed files, prefer `git show
  HEAD:FILE` or a `git worktree` in a scratch directory.
* A checkpoint: `hg addremove`, leaving out the new files below,
  then `hg commit -m "Checkpoint: WHAT_CHANGED"`.

## Files Left Out

* A new file (untracked, not ignored, not a tracked file moved) that
  is binary (a NUL in its first 8 KB), over 50 KB, or named like a
  secret (`.env*`, `*.pem`, `*.key`, `*.p12`, `id_rsa*`,
  `id_ed25519*`) goes into neither `hg` nor `git` until the user
  names it and says to add it.  Files the user keeps but never wants
  versioned go in `untracked/`.  Only new files are checked.
* A commit (`hg` or `git`) that grows its repository (`du` of
  `.git/` or `.hg/store`) by more than 2 MB is undone at once, unless
  the user said the growth is intended: `git reset --soft HEAD~1` or
  `hg rollback` (not `hg strip`, which keeps a backup).  Claude tells
  the user the growth and the commit's largest files, and suggests
  moving one to `untracked/`; it is not pushed.  (Real commits grow
  `.git/` by up to about 0.7 MB.)

## The Commit Point

Either side may propose a commit; both must agree.  When the user
says they are getting ready to commit (e.g. mentions `git commit`),
the user proposes; when the work is at a reasonable point, Claude
does.

1. Blockers: a step half done, failing tests, checkers' findings.
   Claude proposes only with none ("This is a reasonable point for a
   `git commit`.  Commit now?"); when the user proposes with some,
   Claude names them and asks "Commit anyway?".
2. Claude takes a checkpoint (stopping if it was too big), runs `git
   add -A` where `.git/` is, unstages the files left out, and names
   them ("Left out: `PATH` (why, size).  Name one to add it;
   `untracked/` is for files to keep.").  The open items' `Context.md`
   are brought up to date at the end of a round of steps and before a
   `/clear`, not at every commit; the commit messages say what each
   step did.
3. Claude drafts a message ending `Co-Authored-By: Claude MODEL
   <noreply@anthropic.com>` (`MODEL` e.g. `Opus 5.5`) and asks:
   "Commit with this message? (no; mine, and you run `git commit`
   yourself; or yes)".  No: nothing is committed, the changes stay
   staged.  Mine: Claude waits until the user says it is committed.
   Yes: Claude commits with the draft.
4. A commit that grew `.git/` too much is undone (above) and not
   pushed.  Else, when there is a remote, `git push` (the current
   branch to its upstream, never `--force`); on failure Claude tells
   the user and does nothing else.
