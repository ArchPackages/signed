# AGENTS.md

## Packaging notes

- The recipe is imported from `omacom/omarchy-pkgs`
  (`pkgbuilds/signed/`). Review that recipe's history before importing a
  change, and keep the source pointed at
  <https://github.com/MPavleski/signed>.
- Pin the source to a full commit in `_commit`; never build a moving branch.
  The fork publishes no release tags.
- To update: review the fork's changes, set `pkgver` from `src/main.cpp`,
  update `_commit`, run `updpkgsums`, bump `pkgrel` when `pkgver` does not
  change, and regenerate `.SRCINFO` with
  `makepkg --printsrcinfo > .SRCINFO`.
- Download the commit archive independently and compare its SHA-256 with
  `sha256sums` before accepting a new commit; inspect the build scripts for
  unexpected hooks or network access.
- Built packages are published through `ArchPackages/archrepo`. Keep its
  checkout step and build order in sync when the package name or dependencies
  change.
