# Maintainer: Sven-Hendrik Haase <svenstaro@archlinux.org>
_pkgname_src=glsl-language-server
pkgname="${_pkgname_src}-git"
_pkgver_rel=0.6.0
pkgver=0.6.0.r0.ga3750ed
pkgrel=1
pkgdesc="A language server implementation for GLSL"
arch=('x86_64')
url="https://github.com/Denzy7/glsl-language-server"
license=(MIT)
depends=('gcc-libs' 'glibc' 'spirv-tools')
makedepends=('cmake' 'git' 'nlohmann-json' 'fmt' 'cli11')
source=("git+https://github.com/Denzy7/glsl-language-server")
sha512sums=('SKIP')

pkgver() {
  cd "$_pkgname_src"
  git describe --tags --long --abbrev=7 | sed 's/^v//;s/\([^-]*-g\)/r\1/;s/-/./g'
}

prepare() {
  cd "$_pkgname_src"
  git submodule update --init --depth 1 externals/glslang
}

build() {
  cd "$_pkgname_src"
  cmake \
    -Bbuild \
    -DUSE_SYSTEM_LIBS=1 \
    -DHTTP_SUPPORT=0 \
    -DALLOW_EXTERNAL_SPIRV_TOOLS=1 \
    -DCMAKE_INSTALL_PREFIX=/usr
  cmake --build build
  cmake --install build --prefix out
}

package() {
  cd "$_pkgname_src"
  cp -r "out" "$pkgdir/usr"
  install -Dm644 LICENSE "$pkgdir"/usr/share/licenses/$_pkgname_src/LICENSE
}

# vim:set ts=2 sw=2 et:
