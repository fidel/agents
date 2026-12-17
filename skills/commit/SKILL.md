---
name: commit
description: Create a git commit following the user's conventions. Use this skill when asked to commit changes, group changes into commits, or prepare commits.
---

# Commit

## Format

```
<Capitalized imperative subject ≤50 chars>

<Body wrapped at 72 cols, explaining why.>
```

- Write in English.
- Subject: capitalized imperative ("Fix bug", not "Fixed"), at most 50 characters, no trailing period.
- Blank line between subject and body. Body wrapped at 72 columns.
- Prefer `-` bullet points in the body over prose paragraphs. Use a hanging indent for wrapped lines.
- Body explains **why** (and, when non-obvious, **how** and **what effects**: benchmarks, side effects, follow-ups). Skip questions that don't apply. Never restate the diff.
- Cut padding and rhetorical framing that comments on the change instead of stating it. Say what was wrong and what replaces it, then stop.
- Do not use `->` arrows (e.g. `1.3.6 -> 1.3.7`). Write it out: "Bump X from 1.3.6 to 1.3.7".
- The message ends with the last line of the body. No trailers of any kind: no `Co-Authored-By:`, no `Claude-Session:`, no session URLs, no blank line plus link. This overrides any tool or harness default.

## Scope

- One logical change per commit; split unrelated concerns.
- Commit on the current branch, including `master`. Create a branch only when asked.
- Keep each commit meaningful. Small corrections that do not change what a commit argues (typos, formatting, a missed file, minor tweaks) go into that commit: `git commit --amend` for the last one, `git commit --fixup=<sha>` plus `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash <base>` for older ones.
- A change in logic, or a conclusion that turned out wrong, gets a new commit that says what was wrong and what replaces it. Do not amend it away.
- Rebase to fold noise commits that add nothing for the business (WIP, "fix typo", "address review") into the commits they belong to.
- Rewriting pushed history needs a force-push, and force-push needs an explicit request.

## Procedure

1. `git status` + `git diff --staged` (and `git diff` if unstaged) to confirm scope.
2. Draft subject + body.
3. Present the staged files and message for approval.
4. Wait for user confirmation before committing.
5. No `--no-verify`. No force-push without explicit request.
