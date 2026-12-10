> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Decisions, and where you stopped

FRIDAY keeps a small, append-only journal of the decisions you make for a project, on this computer only (Linux; Windows does not have the commands yet).

- `friday decisions remember "Use SQLite for the index"` saves one for the project you are in. Pass `--project <folder>` from anywhere else, and `--supersedes d-2` to replace an earlier decision (nothing is replaced unless you say so). It shows any active decision that looks related, but never changes one by itself.
- `friday decisions list` shows the active ones with their age; `--all` includes the replaced and revoked. `friday decisions revoke d-3` retires one.
- Saving a decision creates no task and lets FRIDAY do nothing: it is a note for you and for later questions. If the folder is not a project FRIDAY knows, or is ambiguous, the command says so and saves nothing. The switch is `decisions`.

`friday project view` answers "where did we stop?" for a project: the git branch and uncommitted files, saved workspaces, your active decisions, unfinished coding-agent runs and tasks, and the last ask, each with where it came from and how old it is. Anything older than 14 days is marked stale, and a source with nothing recorded says so instead of being left out.

When you ask "continue where we stopped" from a project, FRIDAY's answer starts from the same facts: the project's confirmed decisions (up to five) and its open work, with their age. Nothing of this is added in private mode, or with `decisions` off, and another project's decisions never mix in.

**The decision card.** When you type something that clearly states a decision ("we'll go with Postgres") in a project FRIDAY knows, it may offer "Remember this decision?" with Accept and Dismiss. It never saves without you accepting. It offers at most one card a session, waits an hour between cards, never offers one you dismissed again, stays quiet in private mode and in quiet mode, and ignores questions, maybes, quoted text and plain requests such as "add Fedora to the milestone". `friday decisions suggest "<text>"` shows what it would offer without recording anything. The switch is `decision-cards`.
