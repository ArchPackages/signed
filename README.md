# signed — Arch Linux package

Packaging for [Signed](https://github.com/MPavleski/signed) 0.3.2, a desktop
application for signing PDFs and filling them in with text and dates.

Current version: **0.3.2-5**

## Fork provenance

The recipe is forked from the `signed` package in Omarchy's package repository:

<https://github.com/omacom/omarchy-pkgs/tree/master/pkgbuilds/signed>

Originally packaged and maintained by **David Heinemeier Hansson**
<david@hey.com>. Many thanks to him and to the Signed developers.

This fork is maintained by **Miroslav Pavleski** <miroslav@pavleski.net> and is
published through the [ArchPackages pacman repository](https://archpackages.github.io/archrepo/).

## Changes in this fork

- Builds from <https://github.com/MPavleski/signed> instead of
  <https://github.com/omacom/signed>.
- The source is pinned to a full commit, because the fork does not publish
  release tags. It currently points at `5955b5f`, the same commit as upstream
  main and one commit after the `v0.3.2` tag (translation updates).
- Starts at `pkgrel=5`, continuing from Omarchy's `0.3.2-4`. A higher
  `pkgrel` makes systems that enable both repositories upgrade to this build
  of the fork instead of keeping Omarchy's package.

## Notes

- The package installs the app binary, icon, desktop entry, license and README.
- `checkdepends` are carried over from the Omarchy recipe for the app's test
  tooling; the build itself uses CMake and Qt 6.
- To update, point `_commit` at the new fork commit, set `pkgver` from
  `src/main.cpp`, refresh the checksum with `updpkgsums`, and regenerate
  `.SRCINFO` with `makepkg --printsrcinfo > .SRCINFO`.

Build with `makepkg -f`; install with `pacman -U`.
