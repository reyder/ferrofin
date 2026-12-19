# Maintainer: Reyder
pkgname=ferrofin-server
_upstream=ferrofin
pkgver=1.5.3
pkgrel=3
pkgdesc='Rust implementation of the Jellyfin media server'
# jellyfin-ffmpeg is currently available only for x86_64.
arch=('x86_64')
url='https://github.com/mangoleaf/ferrofin'
license=('GPL-3.0-only')
depends=('gcc-libs' 'glibc' 'jellyfin-ffmpeg' 'jellyfin-web')
makedepends=('cargo' 'cmake' 'perl' 'pkgconf' 'rust')
provides=('jellyfin-server' 'ferrofin')
conflicts=('jellyfin-server' 'ferrofin')
replaces=('ferrofin')
optdepends=(
  '7zip: RAR comic archive covers'
)
backup=('etc/ferrofin/config.toml')
source=(
  "$_upstream-$pkgver.tar.gz::https://github.com/mangoleaf/ferrofin/archive/refs/tags/v$pkgver.tar.gz"
  'ferrofin-server.service'
  'ferrofin-server.sysusers'
  'ferrofin-server.tmpfiles'
  'ferrofin.conf'
)
sha256sums=(
  '0e8fb3d38bb3414267e449272e5f76d65021fec94f70d3ab00d1dcbac350f1dc'
  '9dc35d625635522557323195c1206d627a9f5b1aa41b9af6b1f25c63c50226ad'
  '55c2bd56750586400535cfea7a6d43f9604f7adf950580955e9faa9d676f75a4'
  '82d724a289b214b885f808299b1058006620c548a5f46591cae72afb0228ea3d'
  '499b046a199c8c80c761419bdf6d9835e82547df2d8ad42c2cdf70202aca65ec'
)

build() {
  cd "$srcdir/$_upstream-$pkgver"

  FERROFIN_GIT_DESCRIBE="v$pkgver" cargo build --locked --release --package ferrofin-server
}

package() {
  cd "$srcdir/$_upstream-$pkgver"

  install -Dm755 "target/release/ferrofin-server" "$pkgdir/usr/bin/ferrofin-server"
  install -Dm644 "$srcdir/ferrofin-server.service" "$pkgdir/usr/lib/systemd/system/ferrofin-server.service"
  install -Dm644 "$srcdir/ferrofin-server.sysusers" "$pkgdir/usr/lib/sysusers.d/ferrofin-server.conf"
  install -Dm644 "$srcdir/ferrofin-server.tmpfiles" "$pkgdir/usr/lib/tmpfiles.d/ferrofin-server.conf"
  install -Dm644 "$srcdir/ferrofin.conf" "$pkgdir/etc/ferrofin/config.toml"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
  install -Dm644 docs/CONFIG.md "$pkgdir/usr/share/doc/$pkgname/CONFIG.md"
}
