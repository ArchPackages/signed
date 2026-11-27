# Maintainer: Miroslav Pavleski <miroslav@pavleski.net>
# Contributor: David Heinemeier Hansson <david@hey.com>
#
# Recipe forked from omarchy-pkgs (pkgs.omarchy.org). The source is the
# MPavleski/signed fork rather than omacom/signed. The fork publishes no
# release tags, so the source is pinned to a commit.

pkgname=signed
pkgver=0.3.2
pkgrel=5
pkgdesc='Sign PDFs and fill them in with text and dates'
arch=('x86_64' 'aarch64')
url='https://github.com/MPavleski/signed'
license=('MIT')
install='signed.install'
options=('!debug')
depends=(
  'hicolor-icon-theme'
  'noto-fonts'
  'nss'
  'poppler-qt6'
  'qpdf'
  'qt6-base'
  'qt6-declarative'
  'qt6-wayland'
  'xdg-desktop-portal'
)
makedepends=('cmake' 'gcc' 'make')
checkdepends=('openssl' 'python')
# MPavleski/signed main on 2026-11-27, one commit after v0.3.2 (translations).
_commit='5955b5f7b9d9a7720e5188d7d9ce5d7edcbe5997'
source=("$pkgname-$_commit.tar.gz::$url/archive/$_commit.tar.gz")
sha256sums=('cb17f310468a5fdfb8b7bf8a1a06c8a40b18720faff092a891004b56126179ff')

build() {
  cd "$srcdir/$pkgname-$_commit"
  ./bin/build
}

package() {
  cd "$srcdir/$pkgname-$_commit"

  install -Dm755 build/signed "$pkgdir/usr/bin/signed"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 pkgbuild/signed.svg "$pkgdir/usr/share/icons/hicolor/scalable/apps/signed.svg"
  install -Dm644 pkgbuild/signed.desktop "$pkgdir/usr/share/applications/signed.desktop"
  install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
}
