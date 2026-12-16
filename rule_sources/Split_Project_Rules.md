# Split Project Rules

These rules are for a project made of two parts that will become
separate packages, developed side by side in one repository: a
generic base, and an application built on it.  (Here: the base
`layeredtree`, the application `easycadcam`.)

## Parts, Clones and Collections

* The repository is the base's: its top holds the base's package
  (`layeredtree/`), `tests/`, `TASKS/`, `ISSUES/`, the shared
  `RULES/`, and the files of its release.  The application is one
  directory (`easycadcam/`) shaped like the repository it will split
  into: its own package, `tests/`, `TASKS/`, `ISSUES/` and release
  files, so that the split is a copy (`git filter-repo
  --subdirectory-filter`), not a refactor.  The application imports
  the base, never the reverse, and uses only what the base ships.
* Each part keeps its own `TASKS/` and `ISSUES/` at its own top
  (`TASKS/`, `easycadcam/TASKS/`), so its notes go with it when the
  repositories split.  Tags keep their `T.` and `I.` prefixes on
  both sides.  `ai_contexts` is run from the part's top, where it
  finds that part's collections (the base's beside `RULES/`, which is
  shared and changes only when the user asks).
* Paths in a part's files count from that part's own top.
* Each part is developed in its own clone of the repository, with
  its own `hg` repository for Claude's checkpoints.  The
  application's clone edits only the application's directory,
  collections included; the base's clone edits everything else.
* A task that touches both parts belongs to the base: the base's
  clone is the one allowed to edit both (see Interface Changes).  An
  item moves to the other side by copying its directory into the
  other collection, in the base's clone, so that it keeps its tag
  (`ai_contexts transfer` works only between collections found from
  one directory).
* `CLAUDE.md` includes both parts' `TASKS/Startup.md`, so each side
  sees what the other is doing; it never edits the other side's
  items.

## Interface Changes

When the base's interface must change:

1. The application's clone stops: its work is committed and pushed
   (`commit_point()`), even when unfinished, with a message saying
   so.
2. The base's clone pulls, edits both parts, and commits the change
   to both atomically (`BOTH=1 git commit`), with the tests of both
   passing.
3. The application's clone pulls and goes on.

## Pull Before Push

* Before every `git push`, Claude runs `git pull --rebase`.  On a
  conflict, Claude stops and tells the user what conflicts; it never
  resolves a conflict in the other side's files.
* Since each side writes only its own files, a conflict means a rule
  was broken: Claude says which.

## Issue Numbers

* Each collection keeps its own counter, `Issue_Counter.md`, of
  sticky numbers in its own series of letters, so that no number is
  given out twice.  They go on from the shared counter's letter
  at the split, alternating: here, split at `#l`, the base takes
  `#m`, `#o`, `#q`, ..., the application `#n`, `#p`, `#r`, ....
  Numbers already given out keep their meaning.
* After a series' last single letter come its doubled letters (the
  base `#mm01`, `#oo01`, ...; the application `#nn01`, `#pp01`, ...).
* A number from the other side is written with its collection's tag
  when it could be mistaken (`` `T.g~6` #b14 ``).
