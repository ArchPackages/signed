# Maintainer: Miroslav Pavleski <miroslav@pavleski.net>
# Contributor: David Heinemeier Hansson <david@hey.com>
#
# Recipe forked from omarchy-pkgs (pkgs.omarchy.org). The source is the
# MPavleski/signed fork rather than omacom/signed. The fork publishes no
# release tags, so the source is pinned to a commit.

pkgname=signed
pkgver=0.4.0
pkgrel=1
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
# MPavleski/signed main on 2026-11-27, release 0.4.0.
_commit='7a0c69061f0c9719c15168f53718cbe99914c819'
source=("$pkgname-$_commit.tar.gz::$url/archive/$_commit.tar.gz")
sha256sums=('2ae809bee128c38f8d34f7a30dad0bcf5261fb1f0ced143d29f3552500934f8b')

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
