pkgname=python-cython
pkgver=3.1.4
pkgrel=2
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
source=(https://github.com/cython/cython/releases/download/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(9aefefe831331e2d66ab31799814eae4d0f8a2d246cbaaaa14d1be29ef777683)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
