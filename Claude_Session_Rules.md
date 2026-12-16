# Claude Code Session Rules

The Claude Code Session rules are:
* Coding sessions are broken into planned steps labeled `#Sn`, where `n` is a
  positive integer starting from 1.  Coding plans are not rigid; they can be
  changed and rearranged as needed.  In general, at the end of a Step, a
  `git commit` and `git push` is performed; the AI context is saved into
  its files at the end of a round of Steps and before a `/clear`.
* A round's Steps each write basic tests with the code; the heavy checks
  of the tests (e.g. mutation checks) are one Step at the round's end,
  run in a scratch copy while the user tours the result.
* In order to conserve tokens, a coding Step is broken into smaller chunks
  of effort.  These effort chunks are typically limited to a modest number of
  minutes (e.g. 3 minutes).  After each chunk, report the tokens used,
  as a percentage of the context window: the last `/context` the user
  ran plus a rough estimate since then, marked as an estimate.  Claude
  cannot see its own token count; the user's `/context` is the measure.
* Any issues that come up are given a sticky unique number, as the
  General AI Rules give them (a letter and two digits, from the
  project's counter).  Each new issue gets a new number and resolved
  issue numbers do not get reused.  When asked for a prioritized issue list, just list the
  issues from most important to least important without prefixing by priority
  number.  A common request is to ask for the top N issues (e.g. 5).
* A workaround is an issue.  When the work is shaped around a
  constraint (a feature missing or on the wrong side, a hook that
  refuses, a rule in the way), Claude stops and raises it at once as
  a numbered issue, with the workaround's cost against fixing its
  cause, and recommends one.  A test dropped, split or weakened
  because the code can not do something counts.  Claude goes on with
  the steps the issue does not block meanwhile.
* An item the user already agreed to is a step, not a question:
  before raising an issue, Claude looks in the task's notes for an
  earlier decision, and when an issue touches one, says so first
  ("you agreed to X in #S6").

* Every session has a transcript in `~/.claude_transcripts/`, named
  by the session's start time and the project's name, as
  `YYYY-MM-DD_HH:MM_PROJECT.md`.  Claude writes it (and rewrites it,
  to the same name) by running, from the project:
  `python3 ~/public_html/projects/aicontexts/transcripts/session_transcript.py`,
  which prints its path.  The scripts are kept in `aicontexts`'s
  `transcripts/`; only the transcripts go in `~/.claude_transcripts/`.
* Claude's first tool call of every session, before anything else
  and whatever the user's first message asks, is that command; the
  first reply gives the transcript's path.
* Claude runs it again whenever the user's message contains `git
  commit`, after each commit, and before each `/clear`, and gives the
  path each time.

## Refactors

* Audit first: before coding, Claude maps what the refactor's goal
  needs against what exists, and lists every blocker and misplaced
  piece as numbered issues, asked all at once, so that the user
  answers them in one sitting rather than after every step.
* In scope: changes the refactor needs to reach its goal (moving
  misplaced code, letting tests reach code) are part of it, not new
  work to ask about; design questions and changes of behaviour are
  still asked.
* Done means done: a refactor ends when its "done when" is met;
  otherwise every gap left is named with its blocker, never left
  half moved without saying so.
