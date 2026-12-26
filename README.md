# signed — Arch Linux package

Packaging for [Signed](https://github.com/MPavleski/signed) 0.4.0, a desktop
application for signing PDFs and filling them in with text and dates.

Current version: **0.4.0-2**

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
  release tags. It currently points at `7a0c690`, the fork's 0.4.0 release.
- Uses `pkgrel=2`: rebuilt against poppler-qt6 26.12.0-1 and qpdf 12.4.3-1,
  following Omarchy's `0.3.2-8` rebuild against the same libraries. 0.4.0
  still supersedes Omarchy's 0.3.2 for systems that enable both repositories.

## Notes

- The package installs the app binary, icon, desktop entry, license and README.
- `checkdepends` are carried over from the Omarchy recipe for the app's test
  tooling; the build itself uses CMake and Qt 6.
- To update, point `_commit` at the new fork commit, set `pkgver` from
  `src/main.cpp`, refresh the checksum with `updpkgsums`, and regenerate
  `.SRCINFO` with `makepkg --printsrcinfo > .SRCINFO`.

Build with `makepkg -f`; install with `pacman -U`.
