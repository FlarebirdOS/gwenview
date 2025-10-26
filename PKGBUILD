pkgname=gwenview
pkgver=25.08.2
pkgrel=1
pkgdesc="A fast and easy to use image viewer"
arch=('x86_64')
url="https://apps.kde.org/gwenview"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.0-or-later'
)
groups=('kde-applications' 'kde-graphics')
depends=(
    'baloo'
    'cfitsio'
    'exiv2'
    'gcc-libs'
    'glibc'
    'kcolorscheme'
    'kcompletion'
    'kconfig'
    'kconfigwidgets'
    'kcoreaddons'
    'kcrash'
    'kfilemetadata'
    'kguiaddons'
    'ki18n'
    'kiconthemes'
    'kimageannotator'
    'kio'
    'kitemmodels'
    'kitemviews'
    'kjobwidgets'
    'kparts'
    'kservice'
    'kwidgetsaddons'
    'kxmlgui'
    'lcms2'
    'libjpeg-turbo'
    'libkdcraw'
    'libpng'
    'libtiff'
    'libx11'
    'plasma-activities'
    'purpose'
    'qt6-qtbase'
    'qt6-qtmultimedia'
    'qt6-qtsvg'
    'solid'
    'wayland'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
    'wayland-protocols'
)
source=(https://download.kde.org/stable/release-service/${pkgver}/src/${pkgname}-${pkgver}.tar.xz)
sha256sums=(c189967a0e21f0753560e8d87381e888f3d943701db4c1f21bed8b5bb8af1e5a)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D GWENVIEW_SEMANTICINFO_BACKEND="Baloo"
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
