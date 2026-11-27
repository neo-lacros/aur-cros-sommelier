# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-sommelier
pkgver=0.39
pkgrel=1
pkgdesc='ChromiumOS nested Wayland compositor with X11 forwarding and aura-shell bridging'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/vm_tools/sommelier'
license=('BSD-3-Clause')
depends=(
  'gcc-libs'
  'glibc'
  'libdrm'
  'libevdev'
  'libxcb'
  'libxkbcommon'
  'mesa'
  'pixman'
  'protobuf'
  'util-linux'
  'wayland'
  'xorg-xauth'
  'xorg-xwayland'
)
makedepends=(
  'git'
  'gtest'
  'meson'
  'ninja'
  'pkgconf'
  'python'
  'python-jinja'
  'wayland-protocols'
)
backup=('etc/sommelierrc')
options=('!lto')

_local_sommelier_dir=""
_local_guest_dir=""
_local_license=""

_resolve_local_src() {
  _local_sommelier_dir=""
  _local_guest_dir=""
  _local_license=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/tree/src/platform2/vm_tools/sommelier" && \
          -d "${CROS_LOCAL_SRC}/tree/src/platform/container-guest-tools/cros-sommelier" ]]; then
      _local_sommelier_dir="${CROS_LOCAL_SRC}/tree/src/platform2/vm_tools/sommelier"
      _local_guest_dir="${CROS_LOCAL_SRC}/tree/src/platform/container-guest-tools/cros-sommelier"
      _local_license="${CROS_LOCAL_SRC}/tree/src/platform2/LICENSE"
    elif [[ -d "${CROS_LOCAL_SRC}/src/platform2/vm_tools/sommelier" && \
            -d "${CROS_LOCAL_SRC}/src/platform/container-guest-tools/cros-sommelier" ]]; then
      _local_sommelier_dir="${CROS_LOCAL_SRC}/src/platform2/vm_tools/sommelier"
      _local_guest_dir="${CROS_LOCAL_SRC}/src/platform/container-guest-tools/cros-sommelier"
      _local_license="${CROS_LOCAL_SRC}/src/platform2/LICENSE"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_sommelier_dir}" ]]; then
  source=(
    '0001-libwayland-1.24-client-destroy-uaf.patch'
    '0002-arch-systemd-user-units.patch'
  )
  sha256sums=(
    'ce6667ea62aa2e62c3720b2f4f9b50eaeedc870be9a878b47c021f24f08571ff'
    'c7081ff5c3186db5b22125073e3efea9677e382c9aa8f27b9175b47f8d2c6833'
  )
else
  source=(
    'platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main'
    'container-guest-tools::git+https://chromium.googlesource.com/chromiumos/containers/cros-container-guest-tools.git#branch=main'
    '0001-libwayland-1.24-client-destroy-uaf.patch'
    '0002-arch-systemd-user-units.patch'
  )
  sha256sums=(
    'SKIP'
    'SKIP'
    'ce6667ea62aa2e62c3720b2f4f9b50eaeedc870be9a878b47c021f24f08571ff'
    'c7081ff5c3186db5b22125073e3efea9677e382c9aa8f27b9175b47f8d2c6833'
  )
fi

prepare() {
  local src_sommelier="${srcdir}/platform2/vm_tools/sommelier"
  local src_guest="${srcdir}/container-guest-tools/cros-sommelier"
  local src_license="${srcdir}/platform2/LICENSE"

  _resolve_local_src
  if [[ -n "${_local_sommelier_dir}" ]]; then
    src_sommelier="${_local_sommelier_dir}"
    src_guest="${_local_guest_dir}"
    src_license="${_local_license}"
  fi

  rm -rf "${srcdir}/work" "${srcdir}/build"
  mkdir -p "${srcdir}/work/sommelier" "${srcdir}/work/cros-sommelier"

  tar -C "${src_sommelier}" --exclude='./.git' -cf - . | tar -C "${srcdir}/work/sommelier" -xf -
  tar -C "${src_guest}" --exclude='./.git' -cf - . | tar -C "${srcdir}/work/cros-sommelier" -xf -
  install -Dm644 "${src_license}" "${srcdir}/work/LICENSE"

  cd "${srcdir}/work/sommelier"
  patch -Np1 -i "${srcdir}/0001-libwayland-1.24-client-destroy-uaf.patch"

  cd "${srcdir}/work/cros-sommelier"
  patch -Np1 -i "${srcdir}/0002-arch-systemd-user-units.patch"
}

build() {
  arch-meson "${srcdir}/work/sommelier" "${srcdir}/build" \
    -Dtracing=false \
    -Dgamepad=true \
    -Dquirks=true \
    -Dwith_tests=true \
    -Dxwayland_path=/usr/bin/Xwayland \
    -Dxwayland_gl_driver_path=""
  meson compile -C "${srcdir}/build"
}

check() {
  meson test -C "${srcdir}/build" --no-rebuild --print-errorlogs
  "${srcdir}/build/sommelier" --help >/dev/null
  ldd "${srcdir}/build/sommelier" | grep -Fq 'libgbm.so.1'
}

package() {
  install -Dm755 "${srcdir}/build/sommelier" "${pkgdir}/usr/bin/sommelier"

  install -Dm644 "${srcdir}/work/sommelier/protocol/aura-shell.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/aura-shell.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/drm.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/drm.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/fractional-scale-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/fractional-scale-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/gaming-input-unstable-v2.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/gaming-input-unstable-v2.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/gtk-shell.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/gtk-shell.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/idle-inhibit-unstable-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/idle-inhibit-unstable-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/keyboard-extension-unstable-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/keyboard-extension-unstable-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/linux-dmabuf-unstable-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/linux-dmabuf-unstable-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/linux-explicit-synchronization-unstable-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/linux-explicit-synchronization-unstable-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/pointer-constraints-unstable-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/pointer-constraints-unstable-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/relative-pointer-unstable-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/relative-pointer-unstable-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/stylus-unstable-v2.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/stylus-unstable-v2.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/tablet-unstable-v2.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/tablet-unstable-v2.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/text-input-crostini-unstable-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/text-input-crostini-unstable-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/text-input-extension-unstable-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/text-input-extension-unstable-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/text-input-unstable-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/text-input-unstable-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/text-input-x11-unstable-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/text-input-x11-unstable-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/viewporter.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/viewporter.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/xdg-output-unstable-v1.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/xdg-output-unstable-v1.xml"
  install -Dm644 "${srcdir}/work/sommelier/protocol/xdg-shell.xml" \
    "${pkgdir}/usr/share/cros-sommelier/protocol/xdg-shell.xml"

  install -Dm644 "${srcdir}/work/cros-sommelier/sommelier@.service" \
    "${pkgdir}/usr/lib/systemd/user/sommelier@.service"
  install -Dm644 "${srcdir}/work/cros-sommelier/sommelier-x@.service" \
    "${pkgdir}/usr/lib/systemd/user/sommelier-x@.service"
  install -Dm644 "${srcdir}/work/cros-sommelier/sommelierrc" \
    "${pkgdir}/etc/sommelierrc"
  install -Dm644 "${srcdir}/work/cros-sommelier/skel.sommelierrc" \
    "${pkgdir}/etc/skel/.sommelierrc"
  install -Dm644 "${srcdir}/work/cros-sommelier/sommelier.sh" \
    "${pkgdir}/etc/profile.d/sommelier.sh"

  install -Dm644 "${srcdir}/work/sommelier/README.md" \
    "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 "${srcdir}/work/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
