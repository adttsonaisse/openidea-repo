# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi upstream (l0ng-ai/openidea). Tidak memakai debtap dan tidak build dari source.

pkgname=openidea-bin
pkgver=0.1.60
pkgrel=1
pkgdesc='Fast native Rust + Tauri IDE inspired by IntelliJ IDEA (repack dari .deb resmi OpenIDEA)'
arch=('x86_64')
url='https://github.com/l0ng-ai/openidea'
license=('Apache-2.0')
provides=('openidea' 'open-idea')
conflicts=('openidea' 'open-idea' 'openidea-appimage')
depends=(
  'cairo'
  'dbus'
  'gcc-libs'
  'gdk-pixbuf2'
  'glib2'
  'glib-networking'
  'glibc'
  'gstreamer'
  'gtk3'
  'hicolor-icon-theme'
  'libsoup3'
  'wayland'
  'webkit2gtk-4.1'
  'xdg-utils'
)
optdepends=(
  'git: dukungan integrasi Git bawaan di IDE'
  'gst-plugins-good: pemutaran audio dan video di WebKitGTK'
  'gst-plugins-bad: dukungan codec media tambahan'
  'libsecret: penyimpanan kredensial melalui Secret Service'
)
options=('!strip' '!debug')
noextract=("OpenIDEA_${pkgver}_amd64.deb")
source=(
  "OpenIDEA_${pkgver}_amd64.deb::https://github.com/l0ng-ai/openidea/releases/download/v${pkgver}/OpenIDEA_${pkgver}_amd64.deb"
  "${pkgname}-${pkgver}-LICENSE::https://raw.githubusercontent.com/l0ng-ai/openidea/v${pkgver}/LICENSE"
)
sha256sums=(
  '79b9ea2c2ed1af1da16a66b378aa0c83a7fadeb63e86e7d472610e94fc9f06a1'
  'cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30'
)

_deb="OpenIDEA_${pkgver}_amd64.deb"

prepare() {
  cd "$srcdir"

  # File .deb adalah arsip ar. Keluarkan control.tar.* dan data.tar.*
  bsdtar -xf "$_deb"
}

package() {
  cd "$srcdir"

  if ! compgen -G 'data.tar.*' > /dev/null; then
    echo 'data.tar.* tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Isi data.tar.* langsung diekstrak ke pkgdir dengan ownership root:root
  bsdtar --no-same-owner -xf data.tar.* -C "$pkgdir"
  chown -Rh 0:0 "$pkgdir"

  # Semua direktori bisa dibaca/dilalui
  find "$pkgdir" -type d -exec chmod 755 {} +

  # File yang di .deb memang ber-execute bit: pertahankan execute bit-nya
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +

  # Shared library ikut perlu +x supaya dlopen bekerja
  find "$pkgdir" -type f \( -name '*.so' -o -name '*.so.*' \) -exec chmod a+x {} +

  # .desktop dan aset ikon tidak boleh executable
  find "$pkgdir" -type f \( -name '*.desktop' -o -name '*.png' -o -name '*.svg' -o -name '*.json' -o -name '*.ico' \) -exec chmod 644 {} +

  # Entry point di /usr/bin wajib executable
  if [[ -d "$pkgdir/usr/bin" ]]; then
    find "$pkgdir/usr/bin" -type f -exec chmod 755 {} +
  fi

  # Pastikan semua file tidak world/group writable
  find "$pkgdir" ! -type l -exec chmod go-w {} +

  # Pasang lisensi Apache-2.0 upstream
  install -Dm644 "${pkgname}-${pkgver}-LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}
