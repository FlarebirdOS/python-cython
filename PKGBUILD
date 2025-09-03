pkgname=python-cython
pkgver=3.1.3
pkgrel=1
pkgdesc="C-Extensions for Python"
arch=('x86_64')
url="https://cython.org"
license=('Apache-2.0')
depends=(
    'glibc'
    'python'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/cython/cython/releases/download/${pkgver}-1/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(10ee785e42328924b78f75a74f66a813cb956b4a9bc91c44816d089d5934c089)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
