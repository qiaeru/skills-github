---
name: releasing
description: Cut a new version of one of the owner's public GitHub repos. Use when the owner asks to publish, ship, tag, bump, or release a version (patch, minor, major). Promotes the CHANGELOG, commits, tags, and publishes the GitHub Release with gh, in the repo's language.
---

# Release procedure

The owner's request to release is the approval to commit, tag, and publish: run the checks below and do not ask again. The language follows `committing` step 0, and the Git and `gh` rules follow `committing` step 1. When the repo requires a pull request, tag only after the merge.

Unless the owner names the version, read the bump off `[Unreleased]`, or off the commits since the last tag in a repo without a CHANGELOG:

- major: a `**Breaking:**` bullet, a `Removed`, any change users must adapt to, or a `!` or `BREAKING CHANGE:` commit;
- minor: an `Added`, a `Deprecated`, a `Changed` that gives users something new, or a `feat:` commit;
- patch: everything else.

A pre-release (`X.Y.Z-rc.N`) follows the naming of the existing tags and leaves `[Unreleased]` unpromoted, unless the CHANGELOG already carries pre-release sections.

## 1. Pre-flight: run the `committing` checklist

Run the `committing` pass over `<last-tag>..HEAD`, with `<last-tag>` from `git describe --tags --abbrev=0`, or over the whole history on a first release. If the range is empty, stop and tell the owner. Make sure every user-visible change in it has a bullet under `[Unreleased]`, including those committed without one.

Run the project's typecheck, build, tests, or validation script before bumping anything. When the real build only runs in Docker or CI, run the cheapest local equivalent and tell the owner what is still unverified at tag time.

## 2. Bump the version

- Node: `npm version X.Y.Z --no-git-tag-version`, with `--workspaces --include-workspace-root` in a workspace monorepo, or `npm ci` rejects the lockfile. Run it in each folder when several packages have their own lockfile. `git diff` must then show `version` keys only.
- Other ecosystems: the manifest and its lockfile.
- Claude Code plugin: `version` in `.claude-plugin/plugin.json`, then `claude plugin validate .` (`npx -y @anthropic-ai/claude-code plugin validate .` when the CLI is not on PATH).
- No manifest: the tag is the version.

## 3. Promote the CHANGELOG

Rename `[Unreleased]` to `[X.Y.Z] - YYYY-MM-DD` and add an empty `[Unreleased]` above it. Read the date from the shell (`date +%F`). Apply the tightening rule of `committing` step 5 to the whole promoted section, and leave the sections already released alone. Skip this step in a repo without a `CHANGELOG.md`.

On a first release, or when the file already ends with version links, update them too. The very first version links to `<repo-url>/releases/tag/vX.Y.Z` instead of a comparison:

```text
[Unreleased]: <repo-url>/compare/vX.Y.Z...HEAD
[X.Y.Z]: <repo-url>/compare/v<previous>...vX.Y.Z
```

## 4. Commit, tag, and publish

1. Make one `chore(release):` commit, its subject shaped like the previous one (`git log --grep="^chore(release)" -1`), for example `chore(release): cut version X.Y.Z`. When steps 2 and 3 changed nothing, tag the current `HEAD` instead.
2. Before tagging, confirm that the manifest, the CHANGELOG heading, and the tag carry the same version, that the tree is clean, and that the tag is new: `git ls-remote --exit-code --tags origin vX.Y.Z` must exit 2. If the tag exists, stop and tell the owner.
3. Run `git tag -a vX.Y.Z -m "vX.Y.Z"`, then `git push --atomic origin main vX.Y.Z`, so that a rejected `main` never leaves a public tag behind. If the remote moved, rebase per `committing` step 1, move the still-local tag with `git tag -fa`, and push again.
4. Publish with `gh release create vX.Y.Z --verify-tag --notes-file <file>`, plus `--prerelease` for a pre-release. Without `--verify-tag`, gh creates a missing tag on the latest commit of the default branch. The notes are the promoted section verbatim, minus its version heading, which the Release title already gives. Without a CHANGELOG, write them from the commits, in the shape of the previous Release (`gh release view <last-tag>`).

Pass any files to `gh release create` itself, which uploads them to a draft before publishing. In a repo with immutable releases, nothing can be attached after publication and the tag can no longer move, so a wrong release is fixed by a new patch version. A workflow that uploads to a published Release fails there: tell the owner rather than retry it.

If gh reports that the Release already exists, a workflow created it on the tag push: set its notes with `gh release edit vX.Y.Z --notes-file <file>`. If the tag is pushed but no Release exists, rerun `gh release create` and never tag the same version twice.

## 5. Confirm the release automation

Skip this step in a repo without workflows. Otherwise read their `on:` triggers: `push: tags:` fires at the tag push, `release: types: [published]` only once the Release is published, and a plain `push` or `pull_request` workflow is CI on the release commit. Confirm that each run succeeded, rather than only that it started: when a publishing build fails, the tag and the Release exist but the image or package does not.

- Find the run with `gh run list --commit "$(git rev-parse HEAD)" --json databaseId,status,workflowName`, retrying for a few seconds while the list is empty. An abbreviated hash matches nothing.
- Watch it with `gh run watch <id> --exit-status --compact`. Without an ID gh prompts and fails, and without `--exit-status` a failed run exits 0.
- When it fails, read the cause in `gh run view <id> --log-failed`, then fix it or report it.

After releasing a Claude Code plugin, remind the owner that each machine updates it with `claude plugin update <plugin>@<marketplace>`, or on its own if auto-update is on for that marketplace (off by default outside Anthropic's own).
