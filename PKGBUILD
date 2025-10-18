pkgname=xdg-utils-cxx
pkgver=1.0.1
pkgrel=1
pkgdesc="Implementation of the FreeDesktop specifications to be used in C++ projects"
arch=('x86_64')
url="https://github.com/azubieta/xdg-utils-cxx"
license=('MIT')
depends=()
makedepends=(
    'cmake'
    'git'
)
source=(git+ssh://git@github.com/azubieta/xdg-utils-cxx#tag=v${pkgver})
sha256sums=(a2bdc431c6962ff4e8c5be06c8355ce0b212e3f3e79c8ef1ebff5ef280e2ab5c)

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_CXX_FLAGS="${CXXFLAGS} -fPIC -ffat-lto-objects"
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
