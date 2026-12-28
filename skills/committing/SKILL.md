---
name: committing
description: Run the pre-commit and pre-push checklist of the owner's public GitHub repos. Use before every commit, push, or PR, even a one-line change or a plain "push this". Covers the Git and gh workflow (direct-to-main, conventional commits), comment pruning, and docs/CLAUDE.md/CHANGELOG upkeep.
---

# Pre-commit / pre-push checklist

Steps 2 to 5 edit the worktree, so run them before staging; step 1 holds the rules the commit and the push then follow. `releasing` and `scaffolding-repos` point here for the shared rules (steps 0, 1, and 5). Everything here is a default: when the repo's own conventions (its `CLAUDE.md`, its docs, its history) say otherwise, follow the repo.

## 0. Write in the repo's language

Commit messages, PR text, CHANGELOG bullets, and docs follow the language the root `CLAUDE.md` names, or else that of the README and docs. In a repo with nothing written yet, ask the owner once; when nobody can answer, write English and say so in your final report. Conventional-commit prefixes and the CHANGELOG boilerplate and headings (step 5) stay English in every repo.

## 1. Git and GitHub rules

### Commit

- Commit on the default branch and push it, with no feature branch and no pull request unless the owner asks for one or the repo requires it. These skills write `main`: substitute what `git symbolic-ref --short refs/remotes/origin/HEAD` prints (if it fails, `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`). A repo with no remote stays on its current branch.
- If `git status` reports a merge, rebase, cherry-pick, or revert in progress, the index holds its result: finish it or ask the owner, and never unstage or split it.
- One commit per concern, staged with `git add <paths>`. `CHANGELOG.md` is shared by every concern and `git add -p` is interactive, so write each concern's bullet just before staging that concern.
- Conventional commits for messages and PR titles, with `!` on a breaking change (`feat(api)!:`), which `releasing` reads as a major bump. Subjects stay within seventy characters, in the imperative unless the repo's history uses another form, with no final period. Add a body when the diff does not show why the change exists, and a `Fixes #N` footer when the commit resolves an issue.
- Pass multi-line text through a file (`git commit --file`, `--body-file`, `--notes-file`), written outside the worktree and deleted after, since inline strings break on shell quoting.
- Add the `Co-Authored-By` trailer exactly as the harness gives it, with `--trailer "Co-Authored-By: ..."` rather than in the message file, so that it lands last, after any footer.

### Push

- These repos are public. Before pushing, read `git diff <base>` for secrets, `.env` contents, absolute local paths, and personal email addresses. `<base>` is `@{u}`, or `origin/main` without an upstream, or the empty tree `4b825dc642cb6eb9a060e54bf8d69288fbee4904` on a first push. That diff leaves out untracked files, so read the `??` lines of `git status --short` too. A secret that was ever pushed has to be rotated, even if a later commit removes it.
- Before pushing a code change, run the fastest check the repo already defines (lint, typecheck, or test) and fix a failure first. After the push, if a workflow started on that commit, watch its run as `releasing` step 5 describes, and answer a red run with a fix-forward commit or a report to the owner.
- When the remote has moved, `git pull --rebase --autostash` and push again, never a merge commit. Resolve a conflict only when the intent of both sides is clear; otherwise `git rebase --abort` and ask the owner.
- When `main` is protected, move the commit to a branch (`git switch -c <branch>`, then `git branch -f main origin/main`) and open a pull request.
- Amend only what is not pushed yet. Never amend or force-push published history, and never pass `--no-verify` unless the owner asks. After a failed hook there is no commit to amend: fix, stage again, and rerun the same `git commit`.

### GitHub

With `gh` authenticated, do the GitHub side yourself: pull requests, merges, Releases, CI runs, issues. The owner decides and you do the clicks. Without `gh`, give the owner exactly what to paste.

- Create a pull request with `gh pr create --title "..." --body-file <file>`, filling in the repo's template when it has one. The body is a short summary for reviewers: the scope and the expected behavior after the merge. Leave out the `🤖 Generated with [Claude Code]` line, which deliberately overrides the Claude Code default.
- Merge only once the owner approves or asks. Note the head they reviewed (`gh pr view <number> --json headRefOid -q .headRefOid`), wait for every check with `gh pr checks <number> --watch --fail-fast`, since only the required ones block a merge, and report a failure instead of merging. Then run `gh pr merge <number> --delete-branch --match-head-commit <sha>` with `--squash` or `--merge`, whichever the owner uses: without a strategy flag gh prompts and fails. Finish with `git switch main && git pull`.

## 2. Prune the comments in the diff

Read the comments the diff adds and keep only those that explain a non-obvious _why_: a hidden constraint, a subtle invariant, a deliberate workaround. Delete paraphrases of the code, lists of callers, and design-journal remarks; when in doubt, delete. Check that the comments left standing are still accurate.

## 3. Keep the docs current

When the diff changes something a user or contributor might look up (behavior, configuration, an API), update the README or the matching `docs/*.md`, fix the lines the change made stale, and add a CHANGELOG bullet under `[Unreleased]`. Pure visual polish only needs the bullet. A repo without a `CHANGELOG.md` often does without on purpose: skip the bullet and step 5, and do not create the file unasked.

## 4. Keep `CLAUDE.md` current

When the change invalidates or extends something a `CLAUDE.md` records, root or nested, update it, even when it is gitignored: the next session relies on it. Otherwise leave it alone.

## 5. Tighten `[Unreleased]` in `CHANGELOG.md`

Write for the people who use the project: one or two sentences per bullet, with no implementation detail (file paths, color values, refactor steps), and nothing for a change they would never notice. Merge duplicates, and leave the bullets of other concerns alone. Start a breaking change with `**Breaking:**`, under `Changed` or `Removed`, and say what to adapt.

Group the bullets under the Keep a Changelog names (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`), most visible first. The boilerplate and every heading stay English in a French repo too, and only the bullets follow its language: `releasing` looks for the literal `[Unreleased]`, so never translate it.
