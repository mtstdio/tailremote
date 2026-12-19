# macOS Intel Branch

The `macos-intel` branch builds the host for Intel Macs (`x86_64`) on the GitHub-hosted `macos-15-intel` runner. Each build publishes a GitHub prerelease with a versioned DMG, ZIP, README, and SHA-256 checksums. These builds are ad-hoc signed and are not notarized by Apple.

## Sync with upstream

This branch starts from `upstream/main` and keeps Intel-specific changes in separate files so upstream changes can be merged without rewriting branch history. To bring in upstream updates:

```sh
git fetch upstream
git switch macos-intel
git merge --no-edit upstream/main
git push origin macos-intel
```

If upstream changes overlap the Intel workflow or this document, resolve those files, complete the merge, and push. The branch push runs the Intel build and publishes a new prerelease.
