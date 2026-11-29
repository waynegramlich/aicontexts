# Version Control Rules

<!-- --------------------------- 79 characters ---------------------------- -->

Claude follows this logic at the start of each session.  It describes
what Claude does; it is not a program to run.

```python
if exists(".no_version_control_rules"):
    return  # The User declined: do not follow these rules or ask again.

missing = [
    name
    for name in (".git/", ".gitignore", ".hg/", ".hgignore")
    if not exists(name)
]
if missing:
    answer = ask_user(
        "The Version Control Rules have been enabled.  They require "
        f"creating {missing}.  Is it OK to create these?"
    )
    if answer == "yes":
        # `.gitignore` ignores `.hg/`; `.hgignore` ignores `.git/`;
        # both ignore `untracked/`.
        create(missing)
    else:
        create(".no_version_control_rules")
        if on_windows:
            run("attrib +h .no_version_control_rules")
        tell_user(
            "`ai_contexts r deactivate R.vcr` stops loading these rules.  "
            "Deleting `.no_version_control_rules` asks the question again.  "
            "On Windows: `del /a:h .no_version_control_rules` in `cmd`, or "
            "`Remove-Item -Force .no_version_control_rules` in PowerShell."
        )
        return  # Do not follow these rules.

# Follow the rules below.
```

The version control rules are:
* If `.hgignore` does not ignore `.git/`, `.gitignore` does not ignore
  `.hg/`, or either does not ignore `untracked/`, Claude tells the User
  and asks whether to add the entry.
* Claude has exclusive use of `hg`.
* Claude does its regular checkpoints into `hg`, with `hg_checkpoint()`
  below.
* When Claude does an `hg` checkpoint, it does not tell the user.
* The User is allowed to use features of `git`.
* Claude runs `git commit` and `git push` only through `commit_point()`
  below.
* Claude may run every other `git` command without asking, including
  those that modify the commit log or a remote (e.g. `merge`,
  `rebase`, `reset`, `revert`, `cherry-pick`, `pull`, `tag`).
* Claude does an `hg` checkpoint before any `git` command that changes
  state (e.g. `add`, `mv`, `rm`, `restore`, `stash`).  This includes
  a `stash` that is popped straight back, such as one used to see how
  the committed files behave; for that, prefer the read-only `git show
  HEAD:FILE`, or `git worktree` in a scratch directory.
* A new file that `left_out()` rejects (binary, over 50K, or named like
  a secret) goes into neither `hg` nor `git` until the User names it
  and says to add it.  Files the User keeps but never wants versioned
  go in `untracked/`.  Only new files are checked: a tracked file that
  later grows or turns binary, or a secret under an innocent name, is
  not caught here.
* A commit (`hg` or `git`) that grows its repository by more than
  `GROWTH_LIMIT` is undone at once, by `undo_if_too_big()`, and is not
  pushed.  This catches what `left_out()` misses.
* Either side may propose a commit.  When the User says they are
  getting ready to do a commit (e.g. by mentioning `git commit`),
  Claude calls `commit_point("User")`; when Claude thinks the work is
  at a reasonable point, it calls `commit_point("Claude")`.

```python
def left_out(path: str) -> str:
    """Why a new file stays out of `hg` and `git` ("": it does not)."""
    if is_binary(path):  # A NUL byte in its first 8 KB.
        return "binary"
    if size(path) > 50 * 1024:
        return "over 50K"
    if looks_like_a_secret(path):
        # `.env*`, `*.pem`, `*.key`, `*.p12`, `id_rsa*`, `id_ed25519*`.
        return "named like a secret"
    return ""


def files_left_out() -> dict[str, str]:
    """The new files to leave out, each with why."""
    left: dict[str, str] = {}
    # New: untracked, not ignored, and not a tracked file moved.
    for path in new_files():
        why: str = left_out(path)
        if why and not user_said_to_add(path):
            left[path] = f"{why}, {human_size(path)}"
    return left


# Real commits grow `.git/` by up to about 0.7 MB (`scraftcam`'s
# largest: renames and cleanups touching 70-95 files); a stray
# binary or data file is usually far larger.
GROWTH_LIMIT: int = 2 * 1024 * 1024


def repo_size(repo: str) -> int:
    """The bytes `du` counts in `.git/` (repo "git") or `.hg/store`
    (repo "hg")."""


def undo_if_too_big(repo: str, before: int) -> bool:
    """Whether the commit just made in `repo` grew it by more than
    `GROWTH_LIMIT` from `before`; if so, it is undone, its changes
    left staged (`git`) or added (`hg`), and the user is told."""
    growth: int = repo_size(repo) - before
    if growth <= GROWTH_LIMIT or user_said_growth_is_intended():
        return False
    match repo:
        case "git":
            run(["git", "reset", "--soft", "HEAD~1"])
        case "hg":
            # Removes the commit's data; `hg strip` would keep it in
            # a backup bundle.
            run(["hg", "rollback"])
    tell_user(f"That {repo} commit grew the repository by "
              f"{human_size(growth)}, over 2 MB, so it is undone.  "
              f"Its largest files: {largest_files_in_commit()}.  "
              "Move one to `untracked/`, or say the growth is intended.")
    return True


def hg_checkpoint() -> bool:
    """A checkpoint, not told to the user, that leaves out new files
    `left_out()` rejects; whether it was kept (not too big)."""
    excludes: list[str] = [
        f"--exclude=path:{path}" for path in files_left_out()
    ]
    run(["hg", "addremove", *excludes])
    before: int = repo_size("hg")
    run(["hg", "commit", "-m", "Checkpoint: WHAT_CHANGED"])
    return not undo_if_too_big("hg", before)


def commit_blockers() -> list[str]:
    """The reasons the work is not ready to commit (none: it is)."""
    blockers: list[str] = []
    if a_step_is_half_done():
        blockers.append("a step is half done")
    if not tests_pass():
        blockers.append("tests fail")
    if not checkers_pass():  # The project's linters, if any.
        blockers.append("checkers report findings")
    return blockers


def commit_point(proposer: str) -> None:
    """Either side may propose a commit; both must agree to it."""

    # Claude proposes only when nothing blocks a commit; either way
    # the user must agree, and is warned about broken code.
    blockers: list[str] = commit_blockers()
    match proposer:
        case "Claude":
            if blockers:
                return
            if ask_user("This is a reasonable point for a `git commit`.  "
                        "Commit now?") != "yes":
                return
        case "User":
            if blockers:
                if ask_user(f"Not ready to commit: {', '.join(blockers)}.  "
                            "Commit anyway?") != "yes":
                    return

    # Get ready: notes, checkpoint, staging.
    for item in open_ai_contexts_items():
        bring_up_to_date(item.context_md)
    if not hg_checkpoint():
        return  # Too big: fix it first.
    run("git add -A")  # In the directory that contains `.git/`.

    # Unstage the new files `left_out()` rejects, and say which, so
    # that the user can name one to add.
    left: dict[str, str] = files_left_out()
    for path in left:
        run(["git", "restore", "--staged", path])
    if left:
        tell_user("Left out: " + "; ".join(
            f"`{path}` ({why})" for path, why in left.items()) +
            ".  Name one to add it; `untracked/` is for files to keep.")

    # Claude drafts a message; the user rejects it, commits with
    # their own, or accepts Claude's as is.  Claude's draft ends with
    # its trailer, shown to the user as part of the message.
    draft: str = (
        draft_commit_message()
        + "\n\nCo-Authored-By: Claude MODEL <noreply@anthropic.com>"
    )  # `MODEL` is the model's name, e.g. `Opus 5.5`.
    answer: str = ask_user(
        f"Commit with this message?\n\n{draft}\n\n"
        "(no; mine, and you run `git commit` yourself; or yes)"
    )
    before: int = repo_size("git")
    match answer:
        case "no":
            return  # No commit; the changes stay staged.
        case "mine":
            tell_user("Run `git commit` with your message, then tell me "
                      "it is done.")
            wait_until_user_says_committed()
        case "yes":
            run(["git", "commit", "-m", draft])
    if undo_if_too_big("git", before):
        return  # Not pushed.

    # Push when there is a remote.
    if git_remotes():
        run("git push")  # Current branch to its upstream; never `--force`.
        # On failure: tell the user; do nothing else.
```
