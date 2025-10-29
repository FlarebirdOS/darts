pkgname=darts
pkgver=0.32
pkgrel=1
pkgdesc="C++ Template Library for implementation of Double-Array"
arch=('x86_64')
url="http://chasen.org/~taku/software/darts/"
license=(
    'BSD-3-Clause'
    'LGPL-2.1-or-later'
)
depends=('gcc-libs')
source=(http://chasen.org/~taku/software/darts/src/${pkgname}-${pkgver}.tar.gz)
sha256sums=(0dfc0b82f0a05d93b92acf849368e54bf93f1de8ffb31ba0a21e45ab9e269285)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
