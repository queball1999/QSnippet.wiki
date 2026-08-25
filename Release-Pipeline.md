# Release Pipeline

How QSnippet gets from a commit to a signed release: what runs on a pull
request, the step-by-step procedure for publishing a Dev build or a Main
release, and the repository settings that make the gates binding.

## At a glance

| Trigger | Workflow | What runs |
|---|---|---|
| PR into `main` / `dev` / `staging` | `pr_checks.yaml` | flake8 + pytest on Ubuntu and Windows. No build, no publish. |
| Push to `main` / `dev` / `staging` | `python_lint.yaml` | Advisory flake8 report, uploaded as an artifact. |
| Tag `v*.*.*-release` | `build_manager.yaml` | Guard (must be cut from `main`) then lint, tests, both platform builds, GPG signing, public release. |
| Tag `v*.*.*-dev` | `build_manager.yaml` | Same pipeline from any branch; published as a prerelease. |
| Tag `v*.*.*-windows` | `windows_build.yaml` | Windows artifacts only, no release. |
| Tag `v*.*.*-linux` | `linux_build.yaml` | Linux artifacts only, no release. |

Nothing builds until lint and the tests pass: `build-linux` and
`build-windows` both declare `needs: [lint, test]`.

## Tag conventions

```
v0.0.8-release   stable release, must be reachable from main
v0.0.8-dev       Dev-channel prerelease, any branch
v0.0.8-windows   Windows standalone build, no release created
v0.0.8-linux     Linux standalone build, no release created
```

The `guard` job classifies the suffix and, for a release tag, runs
`git merge-base --is-ancestor` against `origin/main`. A release tag cut from a
feature branch fails before anything is compiled. Dev tags skip that check on
purpose; that is the whole point of the Dev channel.

Dev releases are marked `prerelease: true`. Users only ever see them after
setting Settings > Updates > Channel to **dev**, which flips the tag pattern
the updater matches (`utils/update_utils.py`). Both channels resolve to the
same repository and the same pinned signing key.

---

## Which release am I cutting?

| | Dev build | Main release |
|---|---|---|
| Tag | `v0.0.8-dev` | `v0.0.8-release` |
| Branch | any | must be reachable from `main` |
| GitHub release | prerelease | full release |
| Who receives it | only users on the Dev channel | everyone |
| Version in `config/config.yaml` | `0.0.8-dev` | `0.0.8` |

Both run the identical pipeline: guard, lint, tests, Linux build, Windows
build, GPG signing, publish. The only differences are the branch rule and the
prerelease flag.

## Releasing a Dev build

Use this to get a real installer into testers' hands from a feature branch.

**1. Make sure the branch is green.**

```bash
make lint
make test
```

CI re-runs both, and the build stops if either fails.

**2. Set the version in `config/config.yaml`.**

```yaml
version: "0.0.8-dev"
```

This value names every artifact (`QSnippet-0.0.8-dev-windows-installer.exe`)
and is what the installed app reports. Bump it whenever you publish a Dev
build that testers need to distinguish from the last one, for example
`0.0.8-dev2`.

**3. Commit and push the branch.**

```bash
git add config/config.yaml
git commit -m "bump: 0.0.8-dev"
git push
```

**4. Tag and push the tag.**

```bash
make release v0.0.8-dev
```

**5. Watch the run.** Actions, "Build Manager". The guard job should print
`Tag v0.0.8-dev classified as the dev channel`.

**6. Verify.** The release appears on the Releases page marked
*Pre-release*. Install it, or point an existing install at it by setting
Settings > Updates > Channel to **dev**, then Help > Check for Updates.

Dev tags are cheap. Delete and re-cut one if a build fails:

```bash
git tag -d v0.0.8-dev
git push origin :refs/tags/v0.0.8-dev
```

## Releasing to Main

The version bump and the release notice are part of the release, so they go
onto the working branch and merge into `main` in the same pull request. One
PR, one merge, then tag.

**1. On the working branch, drop the prerelease suffix in
`config/config.yaml`.**

```yaml
version: "0.0.8"
```

A stable release should not ship a version string ending in `-dev`. The
updater compares this value against the tag to decide whether an update is
available, and `make release` refuses a `-release` tag whose version does not
match exactly.

**2. Write the release notice** at `notices/v0.0.8-notice.yaml`, following
the shape of the previous one:

```yaml
id: "v0.0.8"
title: "QSnippet 0.0.8"
message: |
  ### Updates
  - What changed, grouped under short headings.

  ### Fixes & reliability
  - Keep it user-facing; leave refactors out.
```

QSnippet shows this after the update installs, and the updater reads the
`notices/` directory directly (`notes.source: auto` in `config/updater.yaml`).
A missing notice means a silent update. Move the previous release's notice
into `notices/history/` in the same commit.

**3. Open the pull request into `main` and merge it once `pr_checks` is
green.** This is the one merge: feature work, version bump, and notice
together. Branch protection requires the PR, so none of it can be pushed
straight to `main`.

**4. Tag from `main`.**

```bash
git checkout main
git pull
make release v0.0.8-release
```

`make release` re-runs the guard job's reachability rule locally, so a tag
that `main` would reject never reaches the remote. See
[Cutting a tag with make release](#cutting-a-tag-with-make-release).

**5. Watch the run.** The guard job must print
`OK: <sha> is reachable from main`.

**6. Verify the published release.** It should carry:

- `QSnippet-0.0.8-windows-installer.exe` and the portable `.zip`
- `QSnippet_0.0.8_amd64.deb`
- a `.sig` beside every artifact
- `SHA256SUMS.txt` and `SHA256SUMS.txt.sig`

The release job generates the checksums and detach-signs every artifact. The
updater enforces both the checksum and the signature, so a release missing the
`.sig` files will not install for anyone.

**7. Smoke test the update path.** From a machine running the previous
version on the Main channel, check for updates and let it install. This
exercises the part CI cannot: download, verify, elevate, install, relaunch.

## Cutting a tag with make release

`make release` (which runs `tools/release.py`) checks locally everything the
pipeline only finds out after a tag is pushed, then creates and pushes the
tag. A rejected tag never reaches the remote, so there is nothing to delete
and re-push when something is wrong.

```bash
make release v0.0.8-release        # check, confirm, tag, push
make release TAG=v0.0.8-dev        # same thing, explicit form
make release v0.0.8-release DRY_RUN=1

python tools/release.py v0.0.8-release --no-push   # tag locally only
python tools/release.py v0.0.8-dev --yes           # skip the prompt
python tools/release.py v0.0.8-dev --remote github # override remote detection
```

The remote is detected rather than assumed, because this repository is cloned
as `github` in some working copies and `origin` in others: the current
branch's upstream wins, then `origin`, then the only remote there is. The
banner prints which one it chose. Any `git push origin ...` snippet below
means whatever `git remote -v` shows in your clone.

What it checks, in order:

1. **Tag shape.** `v<major>.<minor>.<patch>-<suffix>`, suffix one of
   `release`, `dev`, `windows`, `linux`. Anything else triggers no workflow
   at all, so it is rejected rather than pushed into silence.
2. **Version match.** A `-release` tag requires `config/config.yaml` to say
   exactly `0.0.8`; a `-dev` tag only requires the same base version, so
   `0.0.8-dev2` may be tagged `v0.0.8-dev`.
3. **Release notice.** `notices/v0.0.8-notice.yaml` must exist. Fatal for a
   release, a warning for a dev build. If the file is sitting in
   `notices/history/`, the error says so.
4. **Clean working tree**, since a tag points at a commit, not at your
   working directory.
5. **Tag is new**, locally and on `origin`, with the delete command to run if
   it is not.
6. **For `-release` only:** `HEAD` is reachable from `origin/main`, the same
   `git merge-base --is-ancestor` rule the guard job applies. Being on a
   branch other than `main`, or behind its tip, is a warning.

Warnings print and continue; errors print together and exit non-zero without
tagging anything. The confirmation prompt names the commit being tagged.

## Standalone platform builds

To produce artifacts for one platform without publishing a release, for
example to test an installer change:

```bash
make release v0.0.8-windows
make release v0.0.8-linux
```

These run the platform workflow only. Nothing is signed and no GitHub release
is created; collect the files from the workflow run's artifacts. The updater
ignores these tags by design (`tag_pattern: "-release$"`).

## If something goes wrong

**The build failed after the tag was pushed.** Fix the cause, delete the tag
locally and remotely, then re-tag the new commit. GitHub keeps no failed
release, so there is nothing to clean up beyond the tag.

```bash
git tag -d v0.0.8-release
git push origin :refs/tags/v0.0.8-release
```

**A bad release is already published.** Mark the GitHub release as a draft or
delete it, which removes it from the updater's view immediately, then publish
a patch version. Do not re-upload artifacts to an existing release by hand:
manual uploads are unsigned and the updater will reject them.

**The guard job rejected a release tag.** The commit is not reachable from
`origin/main`. Either merge the work to `main` first, or publish it as a
`-dev` tag instead.

---

## Branch and tag protection (one-time setup)

The workflows describe the intent; these repository settings enforce it.

1. **Branch protection on `main`** (Settings, Rules, Rulesets):
   - Require a pull request before merging.
   - Require status checks to pass, and select:
     `lint`, `test (ubuntu-latest)`, `test (windows-latest)`.
   - Require branches to be up to date before merging.
   - Block force pushes.
2. **Tag protection** (Settings, Rules, Tags): protect the pattern `v*` and
   restrict tag creation to maintainers. The guard job already blocks a
   release tag from the wrong commit; this blocks it from the wrong person.
3. **Secrets** used by `build_manager.yaml`:
   - `GPG_PRIVATE_KEY` (base64-encoded private key)
   - `GPG_PASSPHRASE`

Without step 1 the PR checks still run, but a red PR can be merged anyway.

## The branded updater

Every release ships `updater.exe` (Windows) or `updater` (Linux) beside the
application. It is built by `build_updater.yaml` from
[QUpdateTool](https://github.com/queball1999/QUpdateTool), pinned to a tag
(`QUPDATETOOL_REF`) so an upstream change cannot silently alter what ships.

The build order matters. The updater is built first, its SHA-256 is stamped
into `config/build_info.py`, and QSnippet verifies the binary against that
hash before launching it. That hash is the only non-circular way to detect a
tampered updater, so the platform workflows re-hash the artifact after
downloading it rather than trusting the value passed between jobs.

Branding comes from `config/updater.yaml`, which is dual purpose: CI compiles
it into the binary at build time, and QSnippet passes it with `--config` at
run time so a source checkout behaves like a released build. In a released
build the `source:` and `security:` sections are locked into the binary;
editing the YAML afterwards has no effect.

## Building locally

A local build produces the same shape of artifacts as CI, but it is for
install testing only. CI pins QUpdateTool to a tag; your checkout is whatever
you have.

```bash
make updater      # build the branded updater into output/<platform>
make build        # updater, PyInstaller binary, portable archive, installer
make build-deb    # Linux only, after make build
make test         # pytest
make lint         # the same two flake8 passes CI runs
make release TAG  # check and push a release tag, see above
```

`make build` on Windows runs `tools/local_build.ps1`, which builds the
updater, stamps `UPDATER_SHA256` into `config/build_info.py`, runs PyInstaller
and then Inno Setup. The installer script requires `output/windows/updater.exe`
and aborts the compile if it is missing; on Linux, `package-deb.sh` warns
instead and produces a `.deb` with no updater in it.

### The updater needs a QUpdateTool checkout

`tools/build_updater.ps1` and `tools/build_updater.sh` look for one in this
order: the explicit argument, `QUPDATETOOL_DIR`, then `../QUpdateTool2.0` and
`../QUpdateTool` beside this repository.

```bash
git clone https://github.com/queball1999/QUpdateTool.git ../QUpdateTool

# Windows
.\tools\build_updater.ps1 -QUpdateToolPath ..\QUpdateTool
.\tools\build_updater.ps1 -Force            # rebuild instead of reusing

# Linux
QUPDATETOOL_DIR=../QUpdateTool ./tools/build_updater.sh
FORCE=1 ./tools/build_updater.sh
```

Both scripts run the same smoke test CI runs: `--check-only` must exit 10
(update available) or 11 (up to date), which proves the brand, the pinned key,
and the release backend all resolved. An existing binary is reused unless you
force a rebuild.

## Related pages

- **[[Development]]** - environment setup, tests, project structure
- **[[Settings]]** - the update channel toggle users see
