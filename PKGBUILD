# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi lobehub/lobehub. Tidak memakai debtap dan tidak build dari source.

pkgname=lobehub-bin
pkgver=2.3.6
pkgrel=1
pkgdesc='LobeHub Desktop — AI workspace & super-agents desktop app (repack dari .deb resmi)'
arch=('x86_64')
url='https://github.com/lobehub/lobehub'
license=('LicenseRef-LobeHub-Community-License')
provides=('lobehub' 'lobehub-desktop')
conflicts=('lobehub' 'lobehub-desktop')
depends=(
  'gtk3'
  'libnotify'
  'nss'
  'libxss'
  'libxtst'
  'xdg-utils'
  'at-spi2-core'
  'util-linux-libs'
  'libsecret'
  'hicolor-icon-theme'
)
optdepends=(
  'libappindicator-gtk3: dukungan ikon system tray'
)
options=('!strip' '!debug')
noextract=("lobehub-desktop_${pkgver}_amd64.deb")
source=("lobehub-desktop_2.3.6_amd64.deb::https://github.com/lobehub/lobehub/releases/download/v2.3.6/lobehub-desktop_2.3.6_amd64.deb")
sha256sums=('1795e30c74d388a641b37c80ee9d3e16b4646c2ae1aed23a53743f4d710d7b38')

_deb="lobehub-desktop_${pkgver}_amd64.deb"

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

  # Isi data.tar.* langsung dipindahkan ke pkgdir
  bsdtar -xf data.tar.* -C "$pkgdir"

  # Semua direktori bisa dibaca/dilalui
  find "$pkgdir" -type d -exec chmod 755 {} +

  # File yang di .deb memang ber-execute bit: pertahankan execute bit-nya
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +

  # Shared library & native Node addon ikut perlu +x supaya dlopen bekerja
  find "$pkgdir" -type f \( -name '*.so' -o -name '*.so.*' -o -name '*.node' \) -exec chmod a+x {} +

  # .desktop dan aset data tidak boleh executable
  find "$pkgdir" -type f \( -name '*.desktop' -o -name '*.png' -o -name '*.svg' -o -name '*.json' -o -name '*.ico' -o -name '*.html' -o -name '*.dat' -o -name '*.pak' -o -name '*.yml' -o -name '*.txt' \) -exec chmod 644 {} +

  # Arch Linux mendukung unprivileged user namespaces secara default,
  # jadi chrome-sandbox cukup 0755 (tanpa SUID).
  if [[ -f "$pkgdir/opt/LobeHub/chrome-sandbox" ]]; then
    chmod 755 "$pkgdir/opt/LobeHub/chrome-sandbox"
  fi

  # Entry point di /usr/bin wajib executable.
  if [[ -d "$pkgdir/usr/bin" ]]; then
    find "$pkgdir/usr/bin" -type f -exec chmod 755 {} +
  fi

  # .deb upstream membuat symlink /usr/bin/lobehub-desktop di postinst, bukan di data.tar.*.
  # Deteksi path binary dari .desktop (fallback ke /opt/LobeHub/lobehub-desktop).
  local exec_path=""
  local desktop
  desktop=$(find "$pkgdir/usr/share/applications" -maxdepth 1 -name '*.desktop' -print -quit 2>/dev/null || true)
  if [[ -n "$desktop" ]]; then
    exec_path=$(sed -n 's/^Exec=//p' "$desktop" | head -n1 | sed -E 's/^"([^"]+)".*/\1/; s/^([^ ]+).*/\1/')
  fi
  if [[ -z "$exec_path" || ! -e "$pkgdir$exec_path" ]]; then
    exec_path='/opt/LobeHub/lobehub-desktop'
  fi

  if [[ -e "$pkgdir$exec_path" ]]; then
    chmod 755 "$pkgdir$exec_path"
    mkdir -p "$pkgdir/usr/bin"
    ln -sfn "$exec_path" "$pkgdir/usr/bin/lobehub-desktop"
    ln -sfn "$exec_path" "$pkgdir/usr/bin/lobehub"
  fi

  # Ikon upstream ditaruh di hicolor/514x514 (ukuran non-standar di index.theme).
  # Tambahkan symlink di /usr/share/pixmaps supaya semua launcher/DE tetap menemukannya.
  local icon_file
  icon_file=$(find "$pkgdir/usr/share/icons/hicolor" -type f -name 'lobehub-desktop.png' -print -quit 2>/dev/null || true)
  if [[ -n "$icon_file" ]]; then
    mkdir -p "$pkgdir/usr/share/pixmaps"
    ln -sfn "${icon_file#"$pkgdir"}" "$pkgdir/usr/share/pixmaps/lobehub-desktop.png"
  fi
}
