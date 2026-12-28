---
name: scaffolding-repos
description: Scaffold or refresh the generic files of the owner's public GitHub repos. Use when starting, normalizing, or auditing a repo's setup. Covers the .gitignore, the LF .gitattributes, a Keep a Changelog and SemVer CHANGELOG.md, and the GitHub security settings, with comments in the repo's language.
---

# Repo setup

Install or refresh the generic files of a repo, in the language set by `committing` step 0. The skill is idempotent: when a file already exists, merge the missing entries in, keep the repo's own comments, and show the diff and ask before writing.

If a public repo (`gh repo view --json visibility -q .visibility`) has no `LICENSE`, tell the owner that nobody may reuse the code by default, and let them choose. Once they name a license, `gh repo license view <spdx-id>` prints its text: fill in the year and the name, and write it to `LICENSE`.

## 1. Write `.gitignore` and `.gitattributes`

Copy `templates/gitignore` to `.gitignore` and `templates/gitattributes` to `.gitattributes`; `templates/` sits next to this skill. The rules are the same in every language. In a French repo, swap each comment line using this table:

| English comment | French comment |
| --- | --- |
| `# Claude Code working files, local to the dev machine.` | `# Fichiers de travail Claude Code, internes au poste de développement.` |
| `# Local secrets and private keys.` | `# Secrets locaux et clés privées.` |
| `# Operating systems.` | `# Systèmes d'exploitation.` |
| `# Editors and IDEs.` | `# Éditeurs et IDE.` |
| `# Backups and temporary files.` | `# Sauvegardes et fichiers temporaires.` |
| `# Normalize line endings to LF for every text file, any OS.` | `# Normalise les fins de ligne en LF pour tout fichier texte, quel que soit l'OS.` |
| `# Windows batch scripts: cmd.exe misreads them with LF endings.` | `# Scripts batch Windows : cmd.exe les lit mal avec des fins de ligne LF.` |
| `# Binary assets: never touch these even if git guesses wrong.` | `# Fichiers binaires : git n'y touche jamais, même s'il se trompe.` |

A `.gitignore` does not untrack anything. Show the owner what `git ls-files -ci --exclude-standard` lists, and run `git rm --cached <path>` only on the files they confirm, since some repos track `.vscode/` or a `CLAUDE.md` on purpose. A secret found there stays in the history and has to be rotated.

## 2. Create `CHANGELOG.md`

If there is none, copy `templates/CHANGELOG.md` to the repo root as is, in English even in a French repo (`committing` step 5).

## 3. Append ecosystem entries

Offer the `.gitignore` entries the detected stack needs, along with any secret or local database file the template misses. For a stack you are unsure of, `gh repo gitignore view <Stack>` prints GitHub's official template: pick the entries the repo needs, without its English comments in a non-English repo.

If the repo shares a `.claude/settings.json`, replace the `.claude/` line with `.claude/*` followed by `!.claude/settings.json`: git cannot re-include a file whose parent directory is excluded.

## 4. Offer Dependabot

When the repo has workflows and no `.github/dependabot.yml`, offer to copy `templates/dependabot.yml` there, plus one entry in the same shape per package ecosystem detected. The owner may decline the extra pull requests: do not insist.

Once Dependabot covers the actions, offer to pin the third-party ones (outside `actions/` and `github/`) to a full commit SHA with the version as a comment, `uses: owner/action@<sha> # v3.1.0`, since a tag can be moved to malicious code. `gh api repos/<owner>/<action>/commits/<tag> --jq .sha` prints the SHA, and Dependabot updates both parts. Commit this apart from the scaffold, for example as `ci: pin third-party actions`.

## 5. Commit the scaffold

Run the `committing` checklist and commit the generic files as one `chore:` commit, apart from the renormalization of step 6 and from any code change.

## 6. Renormalize line endings

A new `.gitattributes` does not rewrite files already in the index. After the scaffold commit, and only on a clean tree (on a dirty one it would stage unrelated edits), run `git add --renormalize .` and commit the result, if any, on its own: `chore: normalize line endings`.

## 7. Audit the GitHub settings

Skip this step for a private repo, where these features can require a paid plan, and for a repo not on GitHub yet. Without `gh`, give the owner the list below to check under Settings. Read the current state first (`gh` fills in `{owner}` and `{repo}` itself):

```bash
gh api repos/{owner}/{repo} --jq .security_and_analysis
gh api repos/{owner}/{repo}/private-vulnerability-reporting
gh api repos/{owner}/{repo}/immutable-releases
gh api repos/{owner}/{repo}/code-scanning/default-setup
gh api repos/{owner}/{repo}/actions/permissions/workflow
gh api repos/{owner}/{repo}/rulesets
```

Report what is off and offer to enable it. Each item changes the live repo, so apply only what the owner approves:

- Secret scanning and push protection: `gh repo edit --enable-secret-scanning --enable-secret-scanning-push-protection`.
- Dependabot security updates: `gh api -X PUT repos/{owner}/{repo}/vulnerability-alerts`, then the same call on `automated-security-fixes`. The `cooldown` of step 4 does not delay these.
- Private vulnerability reporting: `gh api -X PUT repos/{owner}/{repo}/private-vulnerability-reporting`.
- Code scanning: when the default-setup read lists `languages` and its `state` is `not-configured`, run `gh api -X PATCH repos/{owner}/{repo}/code-scanning/default-setup -f state=configured`. CodeQL is free on a public repo, and a repo with only workflows qualifies (the `actions` language).
- Workflow token: when `default_workflow_permissions` is `write`, run `gh api -X PUT repos/{owner}/{repo}/actions/permissions/workflow -f default_workflow_permissions=read`, so a compromised step cannot push with the token. Before switching, check that every workflow that writes (pushes, publishes a Release, comments) declares what it needs in its own `permissions:` block, or it breaks; flag any workflow with no top-level `permissions:` block at all.
- Default-branch ruleset: when no ruleset targets the default branch, create one through `gh api -X POST repos/{owner}/{repo}/rulesets --input <file>` with `{"name": "protect default branch", "target": "branch", "enforcement": "active", "conditions": {"ref_name": {"include": ["~DEFAULT_BRANCH"], "exclude": []}}, "rules": [{"type": "deletion"}, {"type": "non_fast_forward"}]}`. Plain pushes to `main` still land; only a force-push or a deletion of the branch is refused.
- Immutable releases: `gh api -X PUT repos/{owner}/{repo}/immutable-releases`, only for a repo that publishes Releases. Tell the owner the cost first: a published tag can no longer move, and a workflow that attaches files after publication stops working (`releasing` step 4).
