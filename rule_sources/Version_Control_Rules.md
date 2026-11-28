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
        # `.gitignore` ignores `.hg/`; `.hgignore` ignores `.git/`.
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
* If `.hgignore` does not ignore `.git/`, or `.gitignore` does not ignore
  `.hg/`, Claude tells the User and asks whether to add the entry.
* Claude has exclusive use of `hg`.
* Claude does its regular checkpoints into `hg`.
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
* Either side may propose a commit.  When the User says they are
  getting ready to do a commit (e.g. by mentioning `git commit`),
  Claude calls `commit_point("User")`; when Claude thinks the work is
  at a reasonable point, it calls `commit_point("Claude")`.

```python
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
    hg_checkpoint()
    run("git add -A")  # In the directory that contains `.git/`.

    # Claude drafts a message; the user rejects it, commits with
    # their own, or accepts Claude's as is.
    draft: str = draft_commit_message()
    answer: str = ask_user(
        f"Commit with this message?\n\n{draft}\n\n"
        "(no; mine, and you run `git commit` yourself; or yes)"
    )
    match answer:
        case "no":
            return  # No commit; the changes stay staged.
        case "mine":
            tell_user("Run `git commit` with your message, then tell me "
                      "it is done.")
            wait_until_user_says_committed()
        case "yes":
            run(["git", "commit", "-m", draft])

    # Push when there is a remote.
    if git_remotes():
        run("git push")  # Current branch to its upstream; never `--force`.
        # On failure: tell the user; do nothing else.
```
