# Maintainer: Reyder
pkgname=ferrofin
pkgver=1.5.3
pkgrel=2
pkgdesc='Rust implementation of the Jellyfin media server'
# jellyfin-ffmpeg is currently available only for x86_64.
arch=('x86_64')
url='https://github.com/mangoleaf/ferrofin'
license=('GPL-3.0-only')
depends=('gcc-libs' 'glibc' 'jellyfin-ffmpeg')
makedepends=('cargo' 'cmake' 'perl' 'pkgconf' 'rust')
provides=('jellyfin-server')
conflicts=('jellyfin-server')
optdepends=(
  '7zip: RAR comic archive covers'
  'jellyfin-web: serve the Jellyfin Web client (configure web_dir in config.toml)'
)
backup=('etc/ferrofin/config.toml')
source=(
  "$pkgname-$pkgver.tar.gz::https://github.com/mangoleaf/ferrofin/archive/refs/tags/v$pkgver.tar.gz"
  'ferrofin.service'
  'ferrofin.sysusers'
  'ferrofin.tmpfiles'
  'ferrofin.conf'
)
sha256sums=(
  '0e8fb3d38bb3414267e449272e5f76d65021fec94f70d3ab00d1dcbac350f1dc'
  '994f4b75c675c8705bf5707d831ae5134fd2213a0af66a49c1813b131cbb5efa'
  '55c2bd56750586400535cfea7a6d43f9604f7adf950580955e9faa9d676f75a4'
  'fa03666130af7cdfba5d6a6b0e8ab44d7a354d3df82ce2392214ef7a806c3e94'
  '499b046a199c8c80c761419bdf6d9835e82547df2d8ad42c2cdf70202aca65ec'
)

build() {
  cd "$srcdir/$pkgname-$pkgver"

  FERROFIN_GIT_DESCRIBE="v$pkgver" cargo build --locked --release --package ferrofin-server
}

package() {
  cd "$srcdir/$pkgname-$pkgver"

  install -Dm755 "target/release/ferrofin-server" "$pkgdir/usr/bin/ferrofin-server"
  install -Dm644 "$srcdir/ferrofin.service" "$pkgdir/usr/lib/systemd/system/ferrofin.service"
  install -Dm644 "$srcdir/ferrofin.sysusers" "$pkgdir/usr/lib/sysusers.d/ferrofin.conf"
  install -Dm644 "$srcdir/ferrofin.tmpfiles" "$pkgdir/usr/lib/tmpfiles.d/ferrofin.conf"
  install -Dm644 "$srcdir/ferrofin.conf" "$pkgdir/etc/ferrofin/config.toml"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
  install -Dm644 docs/CONFIG.md "$pkgdir/usr/share/doc/$pkgname/CONFIG.md"
}
