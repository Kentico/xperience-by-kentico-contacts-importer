# Contributing Setup

## Required Software

The requirements to setup, develop, and build this project are listed below.

### .NET Runtime

The exact .NET SDK version in `global.json`

- <https://dotnet.microsoft.com/en-us/download/dotnet/10.0>
- The version is pinned (`rollForward: disable`) because the committed NuGet lock files depend on it. To move to a newer SDK, change `global.json` and run `dotnet restore --force-evaluate`, then commit both.
- Central package transitive pinning is enabled only for `examples/` and `tests/`, so security pins apply to projects run here without adding transitive dependencies to published libraries in `src/`. Their lock files still record the resolved dependencies.

### Node.js Runtime

- [Node.js](https://nodejs.org/en/download) 26 or newer (Xperience 32 requires 24 or newer)
- [NVM for Windows](https://github.com/coreybutler/nvm-windows) or [NVM for macOS](https://github.com/nvm-sh/nvm) to manage multiple installed versions of Node.js
- See `engines` in `src/Kentico.Xperience.Labs.ContactsImporter.Admin/Client/package.json` for specific version requirements

### Aspire CLI

- [Aspire CLI](https://aspire.dev/get-started/install-cli/): runs the sample site with its dev servers ([Run with Aspire](#run-with-aspire)) and the `aspire` MCP server AI agents use. Without it, run `dotnet run --project examples/DancingGoat`.

### GitHub CLI

- [GitHub CLI](https://cli.github.com/), authenticated with access to the repository; used by repository checks and the `create-pull-request` and `update-template` skills

#### Minimum package age

Each npm folder's `.npmrc` sets `min-release-age=3`: npm resolves only versions published at least 3 days ago, so a compromised or broken release is usually caught and pulled first. Dependabot version updates wait the same 3 days (`cooldown` in `.github/dependabot.yml`).

Dependabot security updates skip both, so a merged security fix can lock a version newer than 3 days. `npm ci` and `npm install` still work. `npm update`, or an install that re-resolves that package, fails with `notarget`. Wait until the version is 3 days old, or add the package to `min-release-age-exclude` in that `.npmrc` and remove it again once it is.

The admin client `.npmrc` excludes `@kentico/*` permanently: those versions change only through the `update-xperience` skill, which takes a new Xperience release on the day it ships (Dependabot ignores them).

### Database

The [Azure SQL Database container](https://microsoft.github.io/azure-sql-dev-hub/container/get-started.html) (recommended), SQL Server 2025 (installed, or the [Docker image](https://mcr.microsoft.com/en-us/artifact/mar/mssql/server)), or another version Xperience supports. Xperience 32 deprecates SQL Server 2019 and 2022; see [System requirements](https://docs.kentico.com/documentation/developers-and-admins/installation/system-requirements).

The Azure SQL Database container runs the engine Xperience SaaS uses, with SQL Server 2025's T-SQL (compatibility level 170). CI uses it too. It needs Docker (Windows through WSL2, macOS, or Linux; x64 or ARM64) with 4 GB of memory for the Docker VM.

One server serves every Xperience project on the machine: each project's database has its own name. If you already run one (a container or a local install), use it. Otherwise start one on a free port; 1433 is the default, but pick another if a SQL Server already listens there:

```powershell
$port = 1433
docker run -d --name xperience-sql --restart unless-stopped -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD=Pass@12345 -p "127.0.0.1:${port}:1433" -p "[::1]:${port}:1433" -v xperience-sql-data:/var/opt/mssql mcr.microsoft.com/mssql/azure-sql-db-server:latest
```

With a port other than 1433, pass `-ServerName "localhost,$port"` to `scripts/Initialize-Database.ps1` (see [Database Setup](#database-setup)). `docker port xperience-sql` shows the port of an existing container.

- It is in public preview, for development only, and publishes only a `:latest` tag.
- The port is published on the loopback addresses only, so other machines on your network cannot sign in with the public `sa` password. If `docker port xperience-sql` shows `0.0.0.0`, remove the container and run the command again; the volume keeps the data.
- Its data is in the `xperience-sql-data` named volume: `docker rm` keeps it, `docker volume rm xperience-sql-data` deletes it.

### Email

[Mailpit](https://mailpit.axllent.org) catches DancingGoat's emails on `localhost:1025` (SMTP), with the inbox at <http://localhost:8025>. One container serves every project on the machine:

```powershell
docker run -d --name mailpit --restart unless-stopped -p 1025:1025 -p 8025:8025 axllent/mailpit
```

## Sample Project

### Database Setup

Running the sample project requires an Xperience by Kentico database. AI agents can do the whole local setup (SQL Server, database, dependencies, verification) with the `setup-local` skill. To create the database by hand, run from the repository root:

```powershell
./scripts/Initialize-Database.ps1
```

- Server, database (`xperience-by-kentico-contacts-importer`), and SQL login come from `ConnectionStrings` in `examples/DancingGoat/appsettings.json`. The default targets a Docker SQL Server on `localhost,1433` with the `sa` login. For a server on another port pass `-ServerName "localhost,<port>"`; for a locally installed SQL Server pass `-ServerName` (e.g. `localhost\SQLEXPRESS`) and `-Username ""` for Windows authentication, or `-Username` and `-Password` for a SQL login. The script saves the connection string it used into DancingGoat user secrets, so later runs need no parameters; passing `-ServerName` ignores the saved one.
- The `administrator` account password is `Pass@12345`, or the `XPERIENCE_ADMIN_PASSWORD` environment variable.
- Pass `-LicenseFile <path>` (or set `XPERIENCE_LICENSE_FILE`) to install your Xperience license. Without it, add the license when you first sign in to the administration.
- `-Recreate` drops and recreates an existing database. `-Drop` only drops it.
- The script runs [`kentico-xperience-dbmanager`](https://docs.kentico.com/documentation/developers-and-admins/installation#create-the-project-database), then moves the connection string and `CMSHashStringSalt` it writes into DancingGoat user secrets and restores `examples/DancingGoat/appsettings.json`, so there is nothing to commit. A salt already in user secrets is reused, so one machine keeps one salt. `-SaveTo` changes this (`Salt`, `AppSettings`, `None`); see the script's help.

### Run with Aspire

[Aspire](https://aspire.dev) starts everything together: DancingGoat and the admin client dev server (Proxy mode), with a link to the Mailpit inbox. Install the [Aspire CLI](https://aspire.dev/get-started/install-cli/), then from the repository root:

```powershell
aspire run
```

The dashboard links the live site and the administration. By default DancingGoat uses the database from `scripts/Initialize-Database.ps1`. To use an Azure SQL Database container started by Aspire instead (Docker required; the database is created on first run), set `Sql:UseExistingServer` to `false` in `examples/AppHost` user secrets:

```powershell
dotnet user-secrets set "Sql:UseExistingServer" false --project examples/AppHost
```

Set `XPERIENCE_LICENSE_FILE` before `aspire run` to install the license into a new container database. After its first run, set the channel domains as in step 7 of the `setup-local` skill (`.claude/skills/setup-local/SKILL.md`) so emails link to the local site.

By default DancingGoat sends emails to the machine-wide Mailpit from [Email](#email), and the dashboard shows it as unhealthy when it isn't running. To start a Mailpit container for the run instead, set `Mail:UseExistingServer` to `false`:

```powershell
dotnet user-secrets set "Mail:UseExistingServer" false --project examples/AppHost
```

The root `.mcp.json` registers the Aspire MCP server (`aspire agent mcp`), so AI agents can list resources, read logs, and restart them. `aspire agent init` can also install Aspire's agent skills; note that it adds Aspire telemetry hooks to your global agent settings unless `ASPIRE_CLI_TELEMETRY_OPTOUT=true` is set.

### HTTPS

DancingGoat runs over HTTP by default. When a sample or library needs HTTPS (for example, OAuth sign-in):

1. Trust the ASP.NET Core development certificate once: `dotnet dev-certs https --trust`.
2. `examples/DancingGoat/Properties/launchSettings.json`: put an `https://localhost:<port>` URL first in `applicationUrl` (the e2e tests use the first URL).
3. Update other URLs that name the HTTP site, such as `MANAGEMENT_API_URL` in `.mcp.json`.

The admin client dev server must use HTTPS whenever DancingGoat does. Add `"UseSSL": true` to the `CMSAdminClientModuleSettings` Proxy entry in `examples/DancingGoat/appsettings.Development.json`. `aspire run` reads it and starts the dev server over HTTPS (`ADMIN_CLIENT_HTTPS=true`). Without Aspire, set the variable yourself:

```powershell
$env:ADMIN_CLIENT_HTTPS = 'true'; npm start
```

With `ADMIN_CLIENT_HTTPS=true`, `webpack.config.js` exports the development certificate as PEM files to `%APPDATA%\ASP.NET\https` (`~/.aspnet/https`) on first start. Over HTTP it creates no certificate.

### End-to-end tests

Playwright tests for the live site and the administration live in `tests/e2e`; they need a licensed database. See [`tests/e2e/README.md`](../tests/e2e/README.md).

To generate large import files (CSV, TSV, NDJSON, JSON, XLSX; gzipped or zipped) for performance tests, see [`tests/Kentico.Xperience.Labs.ContactsImporter.Admin.DataGenerator/README.md`](../tests/Kentico.Xperience.Labs.ContactsImporter.Admin.DataGenerator/README.md).

Sample files for users are the e2e fixtures in `tests/e2e/fixtures`, documented in [Sample data](./Sample-Data.md). Do not add sample files elsewhere.

## Configuration

The library reads its settings from one root section in the site's `appsettings.json`, bound to an options class:

- Root key: `ContactsImporter`. The convention for Kentico Labs is `KenticoLabs<ExtensionName>` (`KenticoLabsContactsImporter`), but this key was released before the convention, so it stays.
- Put every setting of the library under it; add no other root keys.
- Keep the key once released: sites that installed the library depend on it.
- List the settings in `docs/Usage-Guide.md`.

## Development Workflow

1. Create a new branch with one of the following prefixes
   - `feat/` - for new functionality
   - `refactor/` - for restructuring of existing features
   - `fix/` - for bugfixes

1. Run `dotnet format` against the `Kentico.Xperience.Labs.ContactsImporter.slnx` solution

   > use `dotnet: format` VS Code task.

1. If you changed TypeScript, run `npm run format`, `npm run lint`, and `npm run typecheck` in its folder (`npm run lint:fix` fixes what it can). CI fails on unformatted or failing code.
   - `tests/e2e`
   - `src/Kentico.Xperience.Labs.ContactsImporter.Admin/Client` – or use the `npm: format - admin client` and `npm: lint - admin client` VS Code tasks

1. Commit changes, with a commit message preferably following the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) convention.

1. Once ready, create a PR on GitHub. The PR will need to have all comments resolved and all tests passing before it will be merged.
   - The PR should have a helpful description of the scope of changes being contributed.
   - Include screenshots or video to reflect UX or UI updates. When the UI shown in the README changes, update its screenshots with `npm run screenshots` in `tests/e2e` (see [README screenshots](../tests/e2e/README.md#readme-screenshots))
   - Indicate if new settings need to be applied when the changes are merged - locally or in other environments
   - Use the `create-pull-request` agent skill (`.claude/skills/create-pull-request/SKILL.md`, works with
     both Copilot and Claude) to push the branch and create or update the PR, with `.github/PULL_REQUEST_TEMPLATE.md`
     filled from git diff and CI evidence instead of writing the description by hand.

1. This repository uses `lf` line endings for text files. EditorConfig and Git enforce this on all platforms; no Git line-ending override is needed.

## Merging pull requests

Use **Merge when ready** to add pull requests to the merge queue. The CI workflow runs for `merge_group` events, testing each queued pull request on top of `main` and the pull requests ahead of it, so open pull requests (for example several Dependabot updates) don't need updating and a new CI run after every merge.

## Repository settings

Set once by a repository admin. Required for repositories in the Kentico organization. Check them with `./scripts/Test-RepositorySettings.ps1` (GitHub CLI authenticated as an admin; see Required Software); it exits 1 while one fails.

- `.github/CODEOWNERS` has a `* @<owner>` line, and GitHub resolves the owner (no errors under the file on GitHub)
- the owner team has the **Admin** role (**Settings** → **Collaborators and teams**)
- no outside collaborators added directly; access goes through teams
- **Settings** → **General** → **Automatically delete head branches**: on
- rulesets for `main`, imported from `.github/rulesets` (**Settings** → **Rules** → **Rulesets** → **New ruleset** → **Import a ruleset**):
  - `protect-main.json` blocks deleting `main` and force pushes, and sets pull-request requirements and allowed merge methods. Every change to `main` goes through a pull request. Repository admins can bypass the pull-request requirements and checks only when merging a pull request; nobody can push or force push to `main` directly.
  - Labs: `protect-main.json` has no review or Copilot requirements and permits squash only. `merge-queue.json` requires the **Build and Test** and **E2E Tests** checks and a squash-only merge queue.
- **Settings** → **Advanced Security**:
  - **Dependency graph**: on, with manifests found (**Insights** → **Dependency graph**)
  - **Dependabot alerts**: on, with the rule that dismisses low-impact alerts for development dependencies (**Dependabot auto-triage rules**)
  - **Dependabot security updates** and **Grouped security updates**: on
- The `XPERIENCE_LICENSE_KEY` Actions and Dependabot secrets are managed by the Kentico organization; delete any repository-level secret of that name, which would override them.

## Releasing

The package version comes from `VersionPrefix` and `VersionSuffix` in `Directory.Build.props`. A release is that version, published from `main`.

1. Set `VersionPrefix` to the new version. For a pre-release, set `VersionSuffix` to `prerelease-1` and raise the number for each further pre-release of the same version.
1. Update the version matrix in `README.md` when the supported Xperience versions change.
1. Merge the change to `main` through a pull request.
1. Run the publish pipeline for `main` (below) and confirm the packages on nuget.org.
1. Test the pre-release in a real project. When it is good, remove the `VersionSuffix` value, merge, and run the publish pipeline again for the full release.

Publish pipeline (Azure DevOps):

1. Run the `.azuredevops/pipelines/build-and-release.yaml` pipeline for `main`. It builds, signs, packs, and after approval pushes the packages to nuget.org.
1. After a successful full release, create the GitHub release and tag `v<version>` on the released commit, with generated release notes.
