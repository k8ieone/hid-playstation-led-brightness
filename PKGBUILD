pkgname=hid-playstation-led-brightness-dkms
pkgver=0.1.0
pkgrel=1
pkgdesc="DKMS package for hid-playstation adding DualSense player LED brightness control"
arch=(any)
url="https://github.com/k8ieone/hid-playstation-led-brightness"
license=(GPL2)
depends=(dkms)
source=(
  "hid-playstation.c"
  "hid-ids.h"
  "Kbuild"
  "Makefile"
  "dkms.conf"
)
sha256sums=('SKIP'
            'SKIP'
            'SKIP'
            'SKIP'
            'SKIP')

package() {
  local moddir="${pkgdir}/usr/src/${pkgname%-dkms}-${pkgver}"

  install -d "${moddir}"
  install -m644 "${srcdir}/hid-playstation.c" "${moddir}/hid-playstation.c"
  install -m644 "${srcdir}/hid-ids.h" "${moddir}/hid-ids.h"
  install -m644 "${srcdir}/Kbuild" "${moddir}/Kbuild"
  install -m644 "${srcdir}/Makefile" "${moddir}/Makefile"

  sed "s/@PKGVER@/${pkgver}/g" "${srcdir}/dkms.conf" \
    > "${moddir}/dkms.conf"
}
