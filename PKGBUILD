pkgname=python-pybind11
pkgver=3.0.1
pkgrel=1
pkgdesc="A lightweight header-only library that exposes C++ types in Python and vice versa"
arch=('x86_64')
url="https://pybind11.readthedocs.org"
license=('BSD-3-Clause')
depends=('python')
makedepends=(
    'boost'
    'cmake'
    'eigen'
    'python-build'
    'python-installer'
    'python-scikit-build-core'
    'python-wheel'
)
source=(https://github.com/pybind/pybind11/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(741633da746b7c738bb71f1854f957b9da660bcd2dce68d71949037f0969d0ca)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D PYTHON_EXECUTABLE=/usr/bin/python3
        -D PYBIND11_INSTALL=TRUE
        -D USE_PYTHON_INCLUDE_DIR=FALSE
        -D PYBIND11_TEST=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

