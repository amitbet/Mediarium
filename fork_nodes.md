# Windows fork notes

This file records every local departure from rdborg/Mediarium (the `upstream`
remote). `origin` is the public amitbet/Mediarium fork; the maintained branch is
`main`. The former `windows-service` branch is retained as historical context;
upstream does not need a reserved local main branch.
The original fork base is upstream v3.2.3 (`86dd096`). Local changes include the
committed Windows adaptation (`635c541`) and the pre-existing AudioBook Bay work
preserved before the 2026-10-24 upstream merge.

## Native Windows runtime

- `cmd/app/main.go`: dispatch to SCM when launched as a Windows service and pass
  a parent context into the application so SCM stop/shutdown cancels it normally.
- `cmd/app/service_windows.go`: native SCM handler, startup/running/stopping
  states, service errors, cancellation, in-process UI restarts, and append-only
  `CONFIG_DIR/service.log`. `service_other.go` preserves console behavior elsewhere.
  `service_windows_test.go` covers stop/shutdown, failure and restart behavior.
- `go.mod`: golang.org/x/sys is a direct dependency for Windows service/routing APIs.
- `internal/torrentclient/gateway_windows.go`: discover the default IPv4 gateway
  through Windows routing/adapter APIs for NAT-PMP. `gateway_other.go` retains the
  original /proc/net/route reader; `portmap.go` shares the parser and mapper.
- `internal/organizer/move.go`: clean input/source/destination paths in MapPath
  before matching, making slash styles consistent on Windows.

## Windows packaging and migration

- `windows/build.ps1`: install frontend dependencies, build the embedded UI, then
  compile a trimmed Windows executable using the root VERSION.
- `windows/install.ps1`: install/update the native LocalService service, wait for
  the old process to exit, configure delayed startup/recovery and environment,
  grant configuration/media access, add firewall rules, and check HTTP readiness.
- `windows/install-tools.ps1`: install checksum-verified x64 7-Zip and par2 tools.
- `windows/migrate-config.py`: copy a Linux configuration using SQLite backup,
  preserve its encryption key, check integrity, and translate stored media/helper
  paths without changing source data or encrypted credentials.
  `windows/test_migrate_config.py` verifies migration behavior.
- `windows/README.md`: build, install, migration, operational paths, limitations
  and uninstall instructions. `.gitignore` excludes Python __pycache__ output.

## AudioBook Bay and category-independent connection tests

These changes were already present but uncommitted in the working tree used for
this upgrade; they are preserved as fork changes, not attributed to upstream.

- `internal/indexers/builtin/audiobookbay.yml`: public audiobook definition,
  mirror addresses, request spacing, normalized queries, audio format/size/date
  extraction, audiobook category and details-page info-hash magnet downloads.
  Seeder counts remain unknown because the site does not supply them.
- `internal/indexers/cardigann_engine.go`: test a site's unfiltered feed instead
  of restricting connection tests to movie/TV categories, allowing book-only sites.
- `internal/indexers/builtin_audiobookbay_test.go`: local HTTP fixtures cover
  headers, query normalization, metadata, category filtering, magnet generation
  and the connection-test regression. No real download is needed for these tests.
- `internal/indexers/definitions_test.go`: locate the fixture definition by ID
  rather than assuming it sorts first when additional built-ins are present.
- `docs/indexers.md`: document AudioBook Bay setup and behavior.

## Windows installers and release automation (2026-10-24)

- `.github/workflows/windows-release.yml`: isolated Windows installer CI on main,
  pull requests, manual dispatch and windows-v<VERSION>.<build> tags. Builds the UI
  and a CGO-free Windows GUI executable, runs lifecycle/migration checks, packages
  both installers, tests actual install/upgrade/uninstall and publishes installers
  with SHA-256 checksums only after success. Upstream's Linux/Docker workflow is
  preserved. No signing certificate or upstream private API registration is bundled.
- `windows/installer.iss`: separate service (admin) and current-user (no elevation)
  Inno Setup installers, stable distinct app identities, uninstallers, Start menu
  controls and optional user sign-in startup. Tools and licences are bundled.
- `windows/setup.ps1`: installer lifecycle, clean stop, private configuration and
  binary backups, port checks, readiness, preserving existing service environment
  and paths, uninstall without deleting user data. Fresh service installs use
  ProgramData media and need no D: drive. User mode uses port 8265 and separate data.
- `windows/package.ps1`: compile both installers, stage pinned tools and licences,
  and write checksums. `windows/test-installers.ps1` exercises both complete flows
  on disposable CI accounts, including key/environment preservation.
- `windows/build.ps1`: optional console-free GUI build and explicit CGO=0.
  `install-tools.ps1` can stage tools in a writable folder without elevation;
  it uses installed 7-Zip for LZMA archives on Windows Server and PowerShell for ZIPs.
  `install.ps1` can configure a freshly packaged executable already at its target
  and grants LocalService read/execute access for custom installation folders.
- `cmd/app/user_windows.go`, `user_windows_test.go`, `main.go`, `service_other.go`:
  native --user-mode/--stop-user-mode dispatch, isolated per-user defaults and log,
  a per-user/session/config named event for single instance and graceful stop,
  verified PID/executable identity before waiting for shutdown, in-process restart,
  and focused lifecycle tests. Non-Windows console behavior is preserved.
- `windows/README.md` documents installers, operational paths, release tags and CI.
- `README.md` links the Windows fork's downloads/guide and names main as the
  maintained branch. `CHANGELOG.md` records the fork's Windows installer features.

## Existing show and season folders (2026-10-25)

- `internal/api/pipeline_tv.go`: reuse the existing show folder for every naming
  preset, including Jellyfin, instead of only when a custom folder format differs
  from the default. Folder templates name new shows; importing more episodes
  preserves an imported show's folder, including a name without the year.
- `internal/api/folder_format.go`: preserve an existing direct season folder for
  the same season (for example `Season 4` instead of creating `Season 04`). The
  selected library root still bounds reuse, so deliberately changing a show's
  destination root continues to work and second copies stay separate.
- `internal/api/folder_format_internal_test.go`: regressions cover Jellyfin,
  Plex and Custom presets, existing show/season spelling, a new season, and an
  explicit destination-root change.

## Upgrade procedure

### 2026-12-04: upstream v4.1.3

Merged stable release `v4.1.3` into `main`. The Windows service and user modes
retain their cancellation context while using upstream's startup diagnostics,
configuration-file loading and event-stream shutdown. Dependency versions
follow upstream, with `golang.org/x/sys` declared directly for Windows support.

### 2026-11-07: upstream v3.9.4

Merged stable release `v3.9.4` into `main`. Resolved CHANGELOG by retaining
both release histories, and go.mod by keeping Windows x/sys direct while using
upstream dependency versions (go mod tidy also marks upstream's dht import direct).
The TV destination conflict retains upstream's translated title for new folders
and the fork's unconditional existing-show and existing-season folder reuse.
Windows runtime, installers and AudioBook Bay changes remain intact.
`internal/api/folders_new_internal_test.go` normalizes fixture paths with
filepath on Windows; fake disk-usage lookups and expected paths now follow the
host path separator without changing production folder-selection behavior.

Validation: production frontend build and all 669 frontend tests pass. Full
cmd/app, organizer, metafiles, libimport, indexers and store suites pass, as do
focused API folder-format/existing-series/new-folder tests and the Python
migration test. Native Windows GUI build with the existing installation's private
API registrations reports 3.9.4 windows/amd64; registrations remain outside Git.
The local service was upgraded after a stopped configuration/key/binary backup.
Live version and embedded UI assets pass HTTP checks; SQLite integrity, all
library counts, encrypted settings/indexer secrets, user password hashes, key,
media path settings and service environment are preserved. Schema is now 0235.
Backup: `C:\ProgramData\Mediarium\backups\before-v3.9.4-20261107-100519`.
No installer lifecycle tests were run against this production machine; the
existing broader Windows torrent fixture-cleanup limitation remains applicable.


### 2026-10-25: upstream v3.7.3

Fetched upstream and merged `v3.7.3` / upstream/main (`f7d1e26`) into `main`
with merge commit `a8ce006`. Resolved the CHANGELOG insertion conflict by retaining
both the Windows fork's Unreleased entry and upstream's v3.7.3 release notes.
Reapplied the folder fix after the merge; Windows documentation now names v3.7.3.

Validation: the production frontend build and CGO-free native Windows GUI build
pass. Focused API folder-format, imported-folder, change-folder, series-path and
upstream release regression tests pass. Full `cmd/app`, `organizer`, `metafiles`
and `libimport` suites pass. Broader API/torrent suites were not run for this fix;
the existing Windows filesystem/torrent limitations below remain applicable.

The local service was upgraded after a stopped database/key/executable backup.
Its media roots now use `D:\media - video` with Movies, Series, Music, Ebooks and
Audiobooks subfolders. Downloads remain in their existing staging folder.
Managed media and recorded paths were migrated together with a per-file manifest;
Star Trek season 4 was consolidated into its original `Season 4` directory and
all ten files attached to the existing series record. Jellyfin's retired media
roots were removed; a scan confirmed one Star Trek series entry at the original
path. Fallout's existing episodes were also attached before future downloads.
These machine-specific data
changes are configuration, not hardcoded defaults in the fork.


### 2026-10-24: upstream v3.7.2

Merged release tag `v3.7.2` (`0fcdaf5`, also upstream/main at fetch time)
into `windows-service` with a merge commit. There were no conflicts. All 22
files differing from upstream are covered by the inventory above. The Windows
README now names v3.7.2 and the required Go 1.26.10 toolchain.

Validation: the Windows build, all 615 frontend tests, Python migration test,
and focused Go service/configuration/organizer/cleanup/indexer/store tests pass.
Selected API restart, folder settings and path-handling tests also pass.
Frontend lint completes with existing upstream warnings. The API filesystem
comparison test `TestFilesystemCheckUsesTheNearestExistingFolder` fails because
upstream's unchanged `internal/organizer/samefs_windows.go` explicitly returns
`supported=false`. Native Windows volume detection remains unsupported; this
is not introduced by the merge. The full torrent suite also retains the Windows
fixture-cleanup limitation described in `windows/README.md`.

Compare `git diff upstream/main -- .` and `git log upstream/main..HEAD` against
this inventory on every merge. Preserve local work before merging a release tag.
Build and test before stopping the installed service. Back up the stopped
configuration (database and encryption key together) and installed executable
before replacement; schema migrations mean binary-only rollback is insufficient.
Native Windows builds retain the upstream VERSION, and do not contain upstream's
private built-in API registrations; configured personal credentials remain in DB.
