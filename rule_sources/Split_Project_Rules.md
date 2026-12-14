# Split Project Rules

These rules are for a project made of two parts that will become
separate packages, developed side by side in one repository: a
generic base, and an application built on it.  (In `scraftcam`: the
base `layeredtree/`, the application `easycadcam/`.)

## Parts, Clones and Collections

* Each part is a top directory of the repository, a package of its
  own; the application imports the base, never the reverse.
* Each part keeps its own `TASKS/` and `ISSUES/` inside its
  directory (`layeredtree/TASKS/`, `easycadcam/TASKS/`), so its
  notes go with it when the repositories split.  Tags keep their
  `T.` and `I.` prefixes on both sides.  `ai_contexts` is run from
  inside the part's directory, where it finds that part's
  collections; at the top it finds only `RULES/`, which is shared
  and changes only when the user asks.
* Each part is developed in its own clone of the repository, with
  its own `hg` repository for Claude's checkpoints.  A clone edits
  only its own part's directory, collections included.
* A task that touches both parts belongs to the base: the base's
  clone is the one allowed to edit both directories (see Interface
  Changes).  An item moves to the other side by copying its
  directory into the other collection, in the base's clone, so that
  it keeps its tag (`ai_contexts transfer` works only between
  collections found from one directory).
* `CLAUDE.md` includes both parts' `TASKS/Startup.md`, so each side
  sees what the other is doing; it never edits the other side's
  items.

## Interface Changes

When the base's interface must change:

1. The application's clone stops: its work is committed and pushed
   (`commit_point()`), even when unfinished, with a message saying
   so.
2. The base's clone pulls, edits both directories, and commits the
   change to both atomically, with the tests of both passing.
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
  at the split, alternating: in `scraftcam`, split at `#l`, the base
  takes `#m`, `#o`, `#q`, ... (`#m01` to `#m99`, then `#o01`), the
  application `#n`, `#p`, `#r`, ....  Numbers already given out
  keep their meaning.
* Each number is a letter and two digits, as the General AI Rules
  say: after `#o99` comes the series' next letter, `#q01`; after its
  last single letter, the series goes on with doubled letters (the
  base `#mm01`, `#oo01`, ...; the application `#nn01`, `#pp01`,
  ...).
* A number from the other side is written with its collection's tag
  when it could be mistaken (`` `T.g~6` #b14 ``).
