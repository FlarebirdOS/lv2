pkgname=lv2
pkgver=1.18.10
pkgrel=1
pkgdesc="Plugin standard for audio systems"
arch=('x86_64')
url="https://lv2plug.in/"
license=('ISC')
makedepends=('meson')
source=(https://lv2plug.in/spec/${pkgname}-${pkgver}.tar.xz)
sha256sums=(78c51bcf21b54e58bb6329accbb4dae03b2ed79b520f9a01e734bd9de530953f)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D docs=disabled
        -D plugins=disabled
        -D tests=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_lv2() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}

}
