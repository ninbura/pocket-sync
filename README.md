# Pocket Sync: unofficial arm64 Linux builds

> [!WARNING]
> **Unofficial.** Not made, signed or supported by the Pocket Sync author (`neil-morrison44`) or Analogue. Report app bugs upstream only if they also happen in official builds.

[Pocket Sync](https://github.com/neil-morrison44/pocket-sync) is AGPL-3.0, and upstream only publishes x86_64 Linux packages. This fork builds the same source, unchanged, for **arm64 (aarch64) Linux**, such as Asahi Linux on Apple Silicon Macs, and other ARM laptops and boards.

**Downloads:** [Releases](../../releases) (`.deb`, `.rpm`, `.AppImage`, and a `.tar.gz` of the file tree).

## How it works
- **`main`** mirrors [neil-morrison44/pocket-sync](https://github.com/neil-morrison44/pocket-sync) exactly. It's force-updated from upstream and never changed here.
- **`arm64-builds`** (this branch) holds only the build workflow, [`.github/workflows/release.yml`](.github/workflows/release.yml).
- Every hour, the workflow checks upstream's latest GitHub release and resolves its tagged commit. It builds only published, non-prerelease upstream releases — never unreleased work on `main`. It builds that commit on GitHub's arm64 runner (`ubuntu-24.04-arm`) and publishes a release here, usually within about an hour of upstream's. The release tag points at that exact upstream commit, and its notes include upstream's release notes.
- Third-party actions in the workflow are pinned to exact commits.
- Run it by hand: Actions → *Build arm64 release* → *Run workflow* (tick *force* to rebuild a commit that already has a release).

## Verify a download
Every release file has a signed [build provenance attestation](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations): proof that it was built by this repo's workflow, from the tagged commit. With the GitHub CLI:

```bash
gh attestation verify Pocket.Sync_7.2.1_arm64.deb -R ninbura/pocket-sync
```

Each release also has `SHA256SUMS`.

## What differs from official builds
- **Nothing in the code.** The build passes `--config '{"bundle":{"createUpdaterArtifacts":false}}'` to Tauri at build time because upstream's signing key is private and upstream's updater manifest has no `linux-aarch64` entry.
- **No auto-update:** upstream's updater publishes no arm64 Linux entry. Update by installing the next release from this repo.

## License
AGPL-3.0, the same as upstream ([LICENSE.md on main](../../blob/main/LICENSE.md)). Source for every release is the tagged upstream commit plus the workflow on this branch.
