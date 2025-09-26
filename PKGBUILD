pkgname=(
    libcamera
    libcamera-ipa
    libcamera-tools
    gst-plugin-libcamera
    python-libcamera
)
pkgbase=libcamera
pkgver=0.5.2
pkgrel=1
pkgdesc="A complex camera support library for Linux, Android, and ChromeOS"
arch=('x86_64')
url="https://libcamera.org/"
makedepends=(
    'cmake'
    'doxygen'
    'git'
    'glib2'
    'gst-plugins-base'
    'googletest'
    'libdrm'
    'libjpeg-turbo'
    'libtiff'
    'libyaml'
    'libyuv'
    'meson'
    'python-jinja2'
    'python-pybind11'
    'python-ply'
    'python-pyyaml'
    'qt6-qtbase'
    'qt6-qttools'
    'sdl2'
    'systemd'
)
source=(git+https://git.libcamera.org/libcamera/libcamera.git#tag=v${pkgver})
sha256sums=(488225254294ca9f181846aa5c4982fc0c1b522f686be619618eaa83b30daaf3)

# prepare() {
#     cd ${pkgbase}
#
#     # add version, so that utils/gen-version.sh may rely on it
#     printf "%s\n" "$pkgver" > .tarball-version
# }
#
# build() {
#     cd ${pkgbase}
#
#     local meson_args=(
#         -D v4l2=enabled
#         -D tracing=disabled
#         -D test=true
#         -D documentation=disabled
#     )
#
#     ${meson_options} "${meson_args[@]}"
#
#     ${meson_build}
# }

package_libcamera() {
    license=(
        'Apache-2.0'
        'CC0-1.0'
        'GPL-2.0-only WITH Linux-syscall-note'
        'GPL-2.0-or-later'
        'LGPL-2.1-or-later'
        'GPL-2.0-or-later WITH Linux-syscall-note OR BSD-3-Clause'
        'GPL-2.0-or-later WITH Linux-syscall-note OR MIT'
    )
    depends=(
        'bash'
        'gcc-libs'
        'glibc'
        'gnutls'
        'libcamera-ipa'
        'libelf'
        'libunwind'
        'libyaml'
        'libyuv'
        'systemd-libs'
    )

    cd ${pkgbase}

    ${meson_install} ${pkgdir}

    _pick ${pkgbase}-ipa ${pkgdir}/usr/lib64/libcamera
    _pick ${pkgbase}-ipa ${pkgdir}/usr/libexec/libcamera

    _pick ${pkgbase}-tools ${pkgdir}/usr/bin/{cam,qcam,lc-compliance}

    _pick gst-plugin-${pkgbase} ${pkgdir}/usr/lib64/gstreamer-*

    _pick python-${pkgbase} ${pkgdir}/usr/lib64/python*
}

package_libcamera-ipa() {
    pkgdesc+=" - signed IPA"
    license=(
        'BSD-2-Clause'
        'CC-BY-SA-4.0'
        'CC0-1.0'
        'GPL-2.0-or-later'
        'LGPL-2.1-or-later'
    )
    depends=(
        'gcc-libs'
        'glibc'
        'libcamera'
    )
    # stripping requires re-signing of IPA libs, so we do it manually
    options=('!strip')

    strip ${pkgname}/usr/libexec/libcamera/*{.so,proxy}

    for _lib in ${pkgname}/usr/libexec/libcamera/*.so; do
        ${pkgbase}/src/ipa/ipa-sign.sh "$(find ${pkgbase}/flarebird-build -type f -iname "*ipa-priv-key.pem")" ${_lib} ${_lib}.sign
    done

    mv -v ${pkgname}/* ${pkgdir}
}

package_libcamera-tools() {
    pkgdesc+=" - tools"
    license=(
        'BSD-2-Clause'
        'CC0-1.0'
        'GPL-2.0-or-later'
        'LGPL-2.1-or-later'
    )
    depends=(
        'gcc-libs'
        'glibc'
        'gtest'
        'libcamera'
        'libdrm'
        'libevent'
        'libjpeg-turbo'
        'libtiff'
        'libyaml'
        'qt6-qtbase'
        'sdl2'
    )
}

package_gst-plugin-libcamera() {
    pkgdesc="Multimedia graph framework - libcamera plugin"
    license=(
        'CC0-1.0'
        'LGPL-2.1-or-later'
    )
    depends=(
        'gcc-libs'
        'glibc'
        'glib2'
        'gstreamer'
        'gst-plugins-base-libs'
        'libcamera'
    )

    mv -v ${pkgname}/* ${pkgdir}
}

package_python-libcamera() {
    pkgdesc+=" - Python integration"
    license=(
        'CC0-1.0'
        'LGPL-2.1-or-later'
    )
    depends=(
        'gcc-libs'
        'glibc'
        'libcamera'
        'python'
    )

    mv -v ${pkgname}/* ${pkgdir}
}
