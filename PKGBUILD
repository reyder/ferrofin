# Maintainer: Reyder
pkgname=ferrofin-server
_upstream=ferrofin
pkgver=1.6.0
pkgrel=2
pkgdesc='Rust implementation of the Jellyfin media server'
# jellyfin-ffmpeg is currently available only for x86_64.
arch=('x86_64')
url='https://github.com/mangoleaf/ferrofin'
license=('GPL-3.0-only' 'BSD-3-Clause' 'IJG')
options=('!lto')
depends=('gcc-libs' 'glibc' 'jellyfin-ffmpeg' 'jellyfin-web')
makedepends=('cargo>=1.100.1' 'cmake' 'nasm' 'perl' 'pkgconf' 'rust>=1.100.1')
provides=('jellyfin-server' 'ferrofin')
conflicts=('jellyfin-server' 'ferrofin')
replaces=('ferrofin')
optdepends=(
  '7zip: RAR comic archive covers'
)
backup=('etc/ferrofin/config.toml')
source=(
  "$_upstream-$pkgver.tar.gz::https://github.com/mangoleaf/ferrofin/archive/refs/tags/v$pkgver.tar.gz"
  'libjpeg-turbo-3.2.1.tar.gz::https://github.com/libjpeg-turbo/libjpeg-turbo/releases/download/3.2.1/libjpeg-turbo-3.2.1.tar.gz'
  'ferrofin-server.service'
  'ferrofin-server.sysusers'
  'ferrofin-server.tmpfiles'
  'ferrofin.conf'
)
sha256sums=(
  '9316bf64ac95761f074e960173f2383a0d0a4dde742f06b5267e1d1428ffc679'
  'c27ad72a68da151177929aa969ae773a2da5ac2af9ce946079314fdac8cece7f'
  '4cdc3bbb8f0c6781bb9dda43bd5b8d25678034c4caaedac06942bd0f9dfacf12'
  '55c2bd56750586400535cfea7a6d43f9604f7adf950580955e9faa9d676f75a4'
  '82d724a289b214b885f808299b1058006620c548a5f46591cae72afb0228ea3d'
  '499b046a199c8c80c761419bdf6d9835e82547df2d8ad42c2cdf70202aca65ec'
)

build() {
  cd "$srcdir/$_upstream-$pkgver"

  cmake -S "$srcdir/libjpeg-turbo-3.2.1" -B "$srcdir/libjpeg-turbo-build" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX="$srcdir/libjpeg-turbo-install" \
    -DCMAKE_INSTALL_LIBDIR=lib \
    -DCMAKE_POSITION_INDEPENDENT_CODE=ON \
    -DENABLE_SHARED=OFF \
    -DENABLE_STATIC=ON \
    -DREQUIRE_SIMD=ON \
    -DWITH_TOOLS=OFF
  cmake --build "$srcdir/libjpeg-turbo-build" --config Release --parallel 4
  cmake --install "$srcdir/libjpeg-turbo-build" --config Release

  export TURBOJPEG_LIB_DIR="$srcdir/libjpeg-turbo-install/lib"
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
  install -Dm644 "$srcdir/libjpeg-turbo-3.2.1/LICENSE.md" \
    "$pkgdir/usr/share/licenses/$pkgname/libjpeg-turbo-LICENSE.md"
  install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
  install -Dm644 docs/CONFIG.md "$pkgdir/usr/share/doc/$pkgname/CONFIG.md"
}
