pkgname=sddm
pkgver=0.21.0
pkgrel=1
pkgdesc="QML based X11 and Wayland display manager"
arch=('x86_64')
url="https://github.com/sddm/sddm"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'bash'
    'dejavu-fonts-ttf'
    'gcc-libs'
    'glibc'
    'libxau'
    'libxcb'
    'linux-pam'
    'noto-fonts'
    'noto-fonts-cjk'
    'noto-fonts-emoji'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'systemd'
    'xorg-server'
    'xorg-xauth'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'python-docutils'
    'qt6-qttools'
)
backup=(
    etc/sddm.conf
    etc/pam.d/sddm
    etc/pam.d/sddm-autologin
    etc/pam.d/sddm-greeter
    usr/share/sddm/scripts/Xsetup
    usr/share/sddm/scripts/Xstop
)
install=${pkgname}.install
source=(https://github.com/sddm/sddm/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz
    sddm-autologin.pam
    sddm-greeter.pam
    sddm.pam)
sha256sums=(f895de2683627e969e4849dbfbbb2b500787481ca5ba0de6d6dfdae5f1549abf
    867c06ee974f46b9222b3dd54eb218615b07bb462e55f70957906a31c1d2bb8a
    ee5de68de53e20f859030c2a07080edbecc4939658cfe7f942cb2ec709762309
    9e8d888d37f14c95a1f778b16a509b60790d116773c2e0dba70fd09a9af5baf5)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
        -D RUNTIME_DIR=/run/sddm
        -D BUILD_MAN_PAGES=ON
        -D BUILD_WITH_QT6=ON
        -D DATA_INSTALL_DIR=/usr/share/sddm
        -D DBUS_CONFIG_FILENAME=sddm_org.freedesktop.DisplayManager.conf
        -D UID_MAX=60513
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    install -v -dm755 -o 64  -g 64  ${pkgdir}/var/lib/sddm
    ${pkgdir}/usr/bin/sddm --example-config > ${pkgdir}/etc/sddm.conf

    sed -i 's/-nolisten tcp//'     ${pkgdir}/etc/sddm.conf
    sed -i '/Numlock/s/none/on/'   ${pkgdir}/etc/sddm.conf
    sed -i 's/qtvirtualkeyboard//' ${pkgdir}/etc/sddm.conf

    sed -i 's#^d\s\+/var/lib/sddm\s\+0750#d /var/lib/sddm 0755#' ${pkgdir}/usr/lib/tmpfiles.d/sddm.conf

    # Don't set PATH in sddm.conf
    sed -r 's|DefaultPath=.*|DefaultPath=/usr/sbin:/usr/bin|g' -i ${pkgdir}/etc/sddm.conf
    # Unset InputMethod https://github.com/sddm/sddm/issues/952
    sed -e "/^InputMethod/s/qtvirtualkeyboard//" -i ${pkgdir}/etc/sddm.conf

    install -vDm644 ${srcdir}/sddm.pam           ${pkgdir}/etc/pam.d/sddm
    install -vDm644 ${srcdir}/sddm-autologin.pam ${pkgdir}/etc/pam.d/sddm-autologin
    install -vDm644 ${srcdir}/sddm-greeter.pam   ${pkgdir}/etc/pam.d/sddm-greeter
}
