---
name: update-template
description: Check the Kentico repository template this repository was created from for newer releases, decide which changes fit this project, and adopt them - CI and Dependabot configuration, agent skills, repository rulesets, docs, Playwright tooling, lint and editor settings, SDK and Node.js minimums. Use every month or two, or when asked to update from, sync with, or check the template.
---

Brings changes from newer releases of the template (`Kentico/repo-template-xperience`) into this repository. `.config/template.json` records the last template commit and release adopted, the setup choices, and changes skipped on purpose. You decide per change whether it fits this project; most releases touch only a few files. Each step ends on its completion criterion; move on only when it holds.

This repository was not created from the template: its history starts in 2023, and commit `afb9e6c` ("Align repo to Xperience repo template (Labs)", 2026-11-16) rebuilt it on the template by hand. This skill was added later, from template release `v2.1.0` (commit `fd42b86`), updated to `v2.1.1`, and adapted here (steps 2, 4, 6, 10, and `-RepoStart` in `Find-TemplateBaseline.ps1`).

## 1. Check the starting state

- `git remote get-url origin` does not point at `Kentico/repo-template-xperience` (the template itself), and `Kentico.Xperience.RepoTemplate.slnx` does not exist (an unset-up repository runs `setup-repo` instead).
- `git status --short` is empty. If not, stop and ask the user how to proceed.
- `gh auth status` succeeds.
- Create a branch `template-update` from the default branch, unless the user names another.

Done when all hold.

## 2. Read the manifest

Read `.config/template.json`:

- `template`: the template repository
- `version`: the last template release adopted. Until the first update, the release the repository was created from: each template release stamps its tag here, so a repository created from `main` between releases records the release before (`null` in repositories created before the template stamped it)
- `commit`: the last template commit adopted (`null` until the first update)
- `setup`: the `setup-repo` choices (family, name, display name, example, admin, GitHub owner, repository slug, author)
- `skipped`: changes not adopted, each with its release and reason

If the file is missing (the repository predates it), create it in that shape. Fill `setup` from the repository: the solution name gives family and name (`Kentico.Xperience.<Name>`: Kentico, `Kentico.Xperience.Labs.<Name>`: Labs, `XperienceCommunity.<Name>`: Community), a `src/*.Admin` project means `noAdmin: false`, `<IsPackable>false</IsPackable>` in `Directory.Build.props` means `example: true`, and `git remote get-url origin` gives owner and slug. Done when the manifest exists with `setup` filled.

For this repository the first run creates it as below (the shape `setup-repo`'s `Rename-Template.ps1` writes; LF line endings, trailing newline):

```json
{
  "template": "Kentico/repo-template-xperience",
  "version": null,
  "commit": null,
  "setup": {
    "family": "Labs",
    "name": "ContactsImporter",
    "displayName": "Contacts Importer",
    "example": false,
    "noAdmin": false,
    "gitHubOrg": "Kentico",
    "repoSlug": "xperience-by-kentico-contacts-importer",
    "author": null
  },
  "skipped": []
}
```

## 3. Fetch the template

Clone it outside the repository, without file contents until needed:

```powershell
$tmpl = Join-Path ([IO.Path]::GetTempPath()) "template-$(Get-Random)"
git clone --bare --filter=blob:none https://github.com/Kentico/repo-template-xperience.git $tmpl
```

Run every later template command as `git -C $tmpl ...`. Done when `git -C $tmpl tag` runs.

## 4. Find the baseline

The baseline is the template commit this repository matches:

1. `commit` from the manifest, if set and in the template (`git -C $tmpl cat-file -e "<commit>^{commit}"` succeeds).
2. Otherwise `version` from the manifest, if set and still a template tag: its commit (`git -C $tmpl rev-list -n 1 <version>`). The repository may hold changes after that release; step 7 then finds them already here and skips them.
3. Otherwise the template commit whose tree equals this repository's first commit's tree. GitHub creates a repository from a template as one commit with the template's files:
   `git rev-parse "$(git rev-list --max-parents=0 HEAD)^{tree}"`, then find that tree in `git -C $tmpl log --format="%H %T" main`.
4. Otherwise (squashed history, or a repository created from an earlier copy of the template, whose commits are not in this template's history): run `./.claude/skills/update-template/scripts/Find-TemplateBaseline.ps1 -Template $tmpl`. It ranks template commits by how many files this repository has unchanged. When several score alike, read what each later one changed (`git -C $tmpl show --stat <commit>`) and check whether this repository has it; the baseline is the last one it has. Prefer commits from before this repository's first commit (`AfterRepo` false). Tell the user the baseline is inferred and why.

This repository has no template commit in its history, so on the first run (no `commit` or `version` in the manifest) item 3 fails and item 4 applies. Its first commit (2023) predates the template, so pass the template alignment commit as the start: `-RepoStart afb9e6c`. This repository took later template changes by hand too (ESLint and Prettier, screenshots), so the best scores can be `AfterRepo` true: there, pick the last commit whose changes this repository has, as above. Step 7 skips any later change already here.

Done when the baseline commit is known.

## 5. List newer releases

Newer releases are the template's `v*` tags whose commit is not an ancestor of the baseline (`git -C $tmpl merge-base --is-ancestor <tag> <baseline>` fails), oldest first. Read each one's notes with `gh release view <tag> --repo Kentico/repo-template-xperience`.

If there are none, report that the repository is up to date, delete the branch, and stop. Done when the list and notes are read.

## 6. Update this skill first

This skill came from a later template release than the repository baseline, and carries local adaptations, so do not replace it whole. Its own base is the release named in this file's introduction (each update brings it to the latest tag). If `git -C $tmpl diff --stat <skill base> <latest tag> -- .claude/skills/update-template` lists changes, merge them in, keeping the adaptations this file's introduction lists:

```powershell
./.claude/skills/update-template/scripts/Compare-TemplateFiles.ps1 -Template $tmpl -Base <skill base> -Target <latest tag> -Paths <changed skill files> -Apply
```

Resolve `conflict` files by hand from `<out>/<path>.merged`, update the release named in the introduction, then read the new `SKILL.md` and continue from its step 5. Skip this skill's files in step 7.

Done when this skill has the latest tag's changes.

## 7. Review each release

For each release, oldest first (`<from>` is the previous release, or the baseline for the first):

1. List its changes: `git -C $tmpl log --first-parent --format="%h %s" <from>..<tag>`. Release notes list only pull requests; commits pushed straight to `main` (before v1.0.0) appear only here.
2. For each pull request, read `gh pr view <number> --repo Kentico/repo-template-xperience --json title,body,files`. Its **Downstream** section says who should adopt it, why, and the follow-up steps. Find a commit's pull request with `gh api repos/Kentico/repo-template-xperience/commits/<sha>/pulls --jq ".[].number"`.
3. See what each changed file means here. The script renders the template's files with this repository's names, in a folder outside the repository, and merges each change into this repository's copy without changing it:
   `./.claude/skills/update-template/scripts/Compare-TemplateFiles.ps1 -Template $tmpl -Base <from> -Target <tag>`
   It lists a status per file (the script's header explains each) and writes `<path>.base`, `.target`, and `.merged` to its output folder. Read the rendered change with `git diff --no-index <out>/<path>.base <out>/<path>.target`.
   When the `setup-repo` skill changed in the release, the script also runs each side's own `Rename-Template.ps1` with this repository's `setup` choices, and lists files whose setup result changed though the template file did not (Source `setup`; for example, ruleset bypass modes). This takes a little longer. Review them like any other change; the pull request that changed `setup-repo` explains why.
4. Decide per change, and note the reason:
   - **adopt**: it fits as is
   - **adapt**: it fits, but this repository's names or local changes need a different form
   - **skip**: not relevant, or already done here

Skip unless the release notes or the Downstream section say otherwise:

- template-only files: `.github/workflows/template-smoke.yml`, the `setup-repo` skill, the `---Template info---` part of `README.md`, `template:upstream` blocks, the template repository's own `.config/template.json` values
- package versions (`Directory.Packages.props`, lock files, `package.json` dependencies): Dependabot handles them
- `examples/DancingGoat` changes from an Xperience update: the `update-xperience` skill owns them
- naming convention changes and folder moves
- changes for parts this repository lacks: `.Admin` project when `setup.noAdmin`, `.azuredevops/` for Community or examples, `publish.yml` for Kentico, Labs, or examples, packaging for examples
- items in `skipped`, unless the project changed so that the reason no longer holds

Weigh the rest against this project: what it builds, what it changed on purpose (see its git history for the files), and whether the change fixes a problem it has. Recommended changes, security fixes, and SDK or Node.js minimum raises are adopted unless something here conflicts.

Done when every change in every newer release has a decision and a reason.

## 8. Apply

Apply the adopt and adapt decisions, release by release:

- Files adopted whole with status `new` or `merged`: rerun the compare script with `-Apply -Paths <those files>`. It writes only those files, with this repository's names and its local changes (ports, secrets) kept.
- Status `conflict`, or a file adopted only in part: edit the repository's file by hand, using `<out>/<path>.merged` (conflict markers show local and template text) or the rendered diff. Keep this repository's own content (project-specific docs text, `references/dancinggoat-overlay.md`, customized skills) and bring in only the template's change around it.
- Status `missing` (this repository removed the file) or `deleted` (the template removed it): decide by hand.
- Write files with LF line endings and no added byte order mark. PowerShell's `Set-Content` writes CRLF on Windows; `-Apply` and the Edit tool do not.

If the compare script fails or its naming is wrong for this repository, the ordered token list is in `.claude/skills/setup-repo/scripts/Rename-Template.ps1` at the tag (`git -C $tmpl show <tag>:<path>`), with values from `setup`; template-marked blocks (`template:<tag>:start` / `end`) are kept or dropped by the same choices as in `setup-repo`.

Then do each adopted change's follow-up steps, and the checks in `AGENTS.md` ("Development") for what changed: `dotnet restore --force-evaluate` after `global.json` or project changes, `dotnet format`, npm format, lint, and typecheck, build and test, screenshots when screenshot tooling or captured UI changed.

Done when every adopted change is applied and the checks pass. On a failure you can't fix, revert that change, record it as skipped with the reason, and tell the user.

## 9. Update the manifest

In `.config/template.json`:

- `version`: the latest release reviewed
- `commit`: that release's commit (`git -C $tmpl rev-list -n 1 <tag>`)
- `skipped`: add each skip whose reason is a choice for this project (not "template-only" or "package version"), as `{ "release", "change", "reason" }`; remove entries adopted now

Delete the template clone. Done when the manifest is updated and the clone is gone.

## 10. Report

List, per release: each change, the decision, and the reason. Then the steps that need a repository admin or maintainer (repository settings, imported rulesets, secrets, and `./scripts/Test-RepositorySettings.ps1` once adopted: this repository does not have it, nor `.github/rulesets/`, yet).

Leave the changes uncommitted; commit only when the user approves, then open the pull request with the `create-pull-request` skill. Done when the report is given.
