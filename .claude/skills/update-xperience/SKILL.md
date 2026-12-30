---
name: update-xperience
description: Update Xperience by Kentico to a newer version - regenerate the DancingGoat example from the new project template, keeping this repository's changes, bump its Kentico packages, and optionally raise the libraries' minimum Xperience version (Kentico NuGet and npm packages). Use when upgrading or refreshing Xperience, Kentico packages, or DancingGoat.
---

`scripts/Update-Xperience.ps1` does the mechanical work: it generates pristine DancingGoat projects for the current and target versions and three-way merges them with `examples/DancingGoat`, so template changes come in and this repository's changes stay. It also updates the Kentico versions DancingGoat uses (`examples/Directory.Packages.props`) and `.config/dotnet-tools.json`.

Two versions, kept apart on purpose:

- **DancingGoat version** – `examples/Directory.Packages.props`. Follows the latest Xperience, so the sample checks the libraries against it.
- **Library minimum** – root `Directory.Packages.props` and admin `Client/package.json` `@kentico/*`. The oldest Xperience the libraries in `src/` support; `src/` and `tests/` build against it. Raised only with `-Libraries`, a deliberate choice (it drops support for older versions).

The DancingGoat version is never below the library minimum. Each step ends on its completion criterion.

## 1. Check the starting state

Run from the repository root. Done when `git status --short` is empty. If there are local changes, stop and ask the user how to proceed.

## 2. Pick the version

Run `./.claude/skills/update-xperience/scripts/Update-Xperience.ps1 [-Version <x.y.z>] [-Libraries] -Preview`. Without `-Version` the target is the latest stable `Kentico.Xperience.Templates`. Ask the user whether to also raise the library minimum (`-Libraries`); default is no, except for a new major version: Xperience does not guarantee that libraries built against an older major version run on the new one, so recommend `-Libraries` and say why. Done when the user accepts both current → target versions. Read the Xperience changelog for breaking changes between them (<https://docs.kentico.com/changelog>) and tell the user which apply. The changelog's system requirements (.NET, Node.js, SQL Server) can also outgrow `global.json` and the `engines` and `node-version` settings: raise them in this change. The database image is the Azure SQL Database container (`:latest`, no version to raise); if the requirements stop listing Azure SQL Database, change it in `.github/workflows`, the `setup-local` skill, `examples/AppHost/AppHost.cs`, and "Database" in `docs/Contributing-Setup.md` together.

## 3. Run the update

Run the same command without `-Preview`. Done when it exits 0, or exits 2 and you have resolved every conflicted file it lists: no `<<<<<<<`, `=======`, or `>>>>>>>` lines remain in `examples/DancingGoat`. Resolve conflicts with [references/dancinggoat-overlay.md](references/dancinggoat-overlay.md). The pristine projects and merge repository stay in the work folder the script prints; `git -C <work>/merge diff base theirs` shows exactly what the template changed.

The target template already includes its DancingGoat version migrations. Do not separately port changelog migrations into `examples/DancingGoat`; only intervene for unresolved merge conflicts or repository-specific overlay code that remains incompatible with the target template.

## 4. Compare root files the template also ships

Skip when DancingGoat was not updated.

The script prints two paths from the target template:

- `.mcp.json`: add any MCP server it has that the root `.mcp.json` lacks, keeping the root's port and secret.
- DancingGoat skills: for each skill folder, bring its content into the root `.claude/skills/<name>/`, keeping the root's `description` and the line saying paths are relative to `examples/DancingGoat/`. A skill with no root copy is added the same way.

Pin `@kentico/management-api-mcp` in the root `.mcp.json` to the target Xperience version; do not use `latest`. Keep the root's port and secret.

Done when every MCP server in the target file exists in the root file, the Management API MCP package version matches the target Xperience version, and every target skill body matches its root copy apart from those two lines.

## 5. Regenerate the DancingGoat database

Skip when DancingGoat was not updated.

Check `Sql:UseExistingServer` first (`dotnet user-secrets list --project examples/AppHost`, else `examples/AppHost/appsettings.json`). When it is `false`, DancingGoat runs on Aspire's database container, and the connection string in `examples/DancingGoat/appsettings.json` points at another server, or none: skip the recreate below. The next `aspire run` updates the container database in place (`database-init` runs with `-IfNotReady`).

After confirming the target in `examples/DancingGoat/appsettings.json` is the intended local database, ask the user to confirm dropping and recreating it. Then run `./scripts/Initialize-Database.ps1 -Recreate`. The script reads the SQL server, database, and authentication details from the existing `CMSConnectionString`, restores the dbmanager tool, and invokes `kentico-xperience-dbmanager` with `--recreate-existing-database`. Do not run this against a shared or production database.

Done when the script exits 0 and the database is recreated for the target Xperience version.

## 6. Update lock files

- With `-Libraries`, in each `src/*/Client` folder: `npm install --no-audit --no-fund`
- `dotnet tool restore`
- `dotnet restore --force-evaluate`, then `dotnet restore --locked-mode`

Done when the locked restore exits 0.

Then review the `Transitive security pins` group in `Directory.Packages.props`: for each pin, remove it, run `dotnet restore --force-evaluate` and `dotnet nuget why <root .slnx> <package>`, and keep the removal when the resolved version is at least the pinned one and restore reports no NU190x vulnerability warning; otherwise restore the pin. Done when every remaining pin is still needed.

## 7. Fix breaking changes

Build with `dotnet build --configuration Release --no-restore`. Fix every error in `src/` and `tests/` caused by the new version, guided by the changelog from step 2. Without `-Libraries`, `src/` still builds against the library minimum; an error or test failure in DancingGoat or `tests/e2e` that comes from the library means it does not work on the new Xperience version: stop and ask the user whether to fix the library (keeping the minimum) or raise the minimum. Done when the build has no errors.

## 8. Validate

1. `dotnet test --configuration Release --no-build`
2. `dotnet format --no-restore --verify-no-changes`
3. In each `src/*/Client`: `npm run typecheck`, `npm run lint`, and `npm run format:check`

Done when all three pass.

## 9. Update docs

With `-Libraries`, set the minimum Xperience version in the `README.md` version matrix to the target version so it matches the root `Directory.Packages.props`. When the current library version is already on nuget.org, keep its row and add one for the next version instead: dropping support for an Xperience version is a breaking change, so raise the major version in `VersionPrefix` (`Directory.Build.props`). Without `-Libraries`, leave the matrix. Done when every Xperience version mentioned in `README.md` and `docs/` is intentional.

## 10. Report

List: current → target DancingGoat version and library minimum, packages and tools changed, conflicts and how each was resolved, breaking changes fixed, validation results, and the maintainer's next step: update any other existing local databases with `dotnet run --project examples/DancingGoat -- --kxp-update` (see <https://docs.kentico.com/documentation/developers-and-admins/installation/update-xperience-by-kentico-projects>); DancingGoat's database was recreated in step 5.
