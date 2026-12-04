# Personal preferences

## Comments

Default to no comments. When one helps, keep it to a line or two on *why* (the
constraint, the tradeoff, the thing that bites), never *what*. Justifications for
a change belong in the PR body, not the source. Applies to migrations and tests too.

## Writing

No em dashes in prose (docs, Notion, Slack, PR bodies). They read as AI-generated;
use colons, commas, periods, or parentheses.

## Git

- When I ask you to commit, push the branch too; don't stop and ask. A commit
  instruction covers the push. I work on PR branches, so an unpushed commit
  hasn't reached the thing I'm actually looking at. Report the pushed ref range.
- This is about the push, not about whether to commit: still only commit when
  asked, and still branch first if somehow on the default branch.

## Shell Tools

When using bash, use `rg` instead of `grep` and `fd` instead of `find`.

Don't `cd` into another repo before running git or gh. Use `git -C <dir>` and
`gh -R <owner/repo>` instead (pass the branch explicitly to `gh pr view`).
Chaining `cd` with git trips a safety prompt that the allowlist can't bypass.
