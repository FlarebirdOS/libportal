pkgname=(
    libportal
    libportal-docs
    libportal-gtk3
    libportal-gtk4
    libportal-qt
)
pkgbase=libportal
pkgver=0.9.1
pkgrel=1
pkgdesc="GIO-style async APIs for most Flatpak portals"
arch=('x86_64')
url="https://github.com/flatpak/libportal"
license=('LGPL-3.0-only')
makedepends=(
    'gcc-libs'
    'git'
    'glib2'
    'glib2-devel'
    'glibc'
    'gobject-introspection'
    'gtk3'
    'gtk4'
    'meson'
    'python-gi-docgen'
    'qt6-qtbase'
    'qt6-qttools'
    'vala'
)
source=(git+ssh://git@github.com/flatpak/libportal#tag=${pkgver})
sha256sums=(6055da27b6198bf3e3854ed696f782dca2d14fee91cf9cfc6c3f3a0bf2a9eb27)

prepare() {
    cd ${pkgbase}

    # Fix build against Qt 6.9
    git cherry-pick -n 796053d2eebe4532aad6bd3fd80cdf3b197806ec
}

build() {
    cd ${pkgbase}

    local meson_args=(
        -D docs=true
        -D backend-qt5=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_libportal() {
    depends=(
        'gcc-libs'
        'glib2'
        'glibc'
    )

    cd ${pkgbase}

    ${meson_install} ${pkgdir}

    _pick docs ${pkgdir}/usr/share/doc

    local x
    for x in gtk3 gtk4 qt6; do
        _pick ${x} ${pkgdir}/usr/include/libportal-${x}
        _pick ${x} ${pkgdir}/usr/lib64{,/pkgconfig}/libportal-${x}.*

        if [[ ${x} == gtk* ]]; then
        _pick ${x} ${pkgdir}/{usr/lib64/girepository-1.0,usr/share/gir-1.0}/Xdp${x^}-1.0.*
        _pick ${x} ${pkgdir}/usr/share/vala/vapi/libportal-${x}.*
        fi
    done
}

package_libportal-docs() {
    pkgdesc+=" - API documentation"

    mv docs/* ${pkgdir}
}

package_libportal-gtk3() {
    pkgdesc+=" - GTK 3 backend"
    depends=(
        'gcc-libs'
        'glib2'
        'gtk3'
        'libportal'
    )

    mv gtk3/* ${pkgdir}
}

package_libportal-gtk4() {
    pkgdesc+=" - GTK 4 backend"
    depends=(
        'gcc-libs'
        'glib2'
        'gtk4'
        'libportal'
    )

    mv gtk4/* ${pkgdir}
}

package_libportal-qt() {
    pkgdesc+=" - Qt 6 backend"
    depends=(
        'gcc-libs'
        'glib2'
        'glibc'
        'libportal'
        'qt6-qtbase'
    )

    mv qt6/* ${pkgdir}
}
