# Maintainer: vutung2311

pkgname=zalo-for-linux
pkgver=26.12.10
_commit=07312b318e2e0597f5e71618aa22b91450a8976b
_zadark_ver=26.3
_onnx_ver=1.30.0
_electron=electron43
pkgrel=1
pkgdesc="Unofficial Zalo desktop client for Linux with ZaDark integration"
arch=('x86_64' 'aarch64')
url="https://github.com/VN-Linux-Family/zalo-for-linux"
license=('BSD-3-Clause' 'LicenseRef-Zalo-Proprietary')
depends=(
  "$_electron"
  'python'
  'libpulse'
  'alsa-utils'
  'libpipewire'
  'libx11'
  'libxcb'
  'libxext'
  'libglvnd'
  'fontconfig'
  'libxkbcommon'
  'libxkbcommon-x11'
  'openssl'
  'xz'
  'zlib'
)
makedepends=(
  'git'
  'nodejs'
  'npm'
  'rust'
  'clang'
  '7zip'
  'wget'
)
optdepends=(
  'pipewire-pulse: recommended PulseAudio server for voice and video calls'
  'pulseaudio: alternative audio server for voice and video calls'
  'xdg-desktop-portal: native screenshot capture on Wayland'
)
provides=('zalo')
conflicts=('zalo' 'zalo-for-linux-bin')
options=('!strip' '!lto')
source=(
  "${pkgname}::git+https://github.com/VN-Linux-Family/zalo-for-linux.git#commit=${_commit}"
  "zadark::git+https://github.com/quaric/zadark.git"
  "ZaloSetup-universal-${pkgver}.dmg::https://res-download-pc.zadn.vn/mac/ZaloSetup-universal-${pkgver}.dmg"
  "microsoft.ml.onnxruntime.${_onnx_ver}.nupkg::https://api.nuget.org/v3-flatcontainer/microsoft.ml.onnxruntime/${_onnx_ver}/microsoft.ml.onnxruntime.${_onnx_ver}.nupkg"
)
noextract=(
  "ZaloSetup-universal-${pkgver}.dmg"
  "microsoft.ml.onnxruntime.${_onnx_ver}.nupkg"
)
# Run `updpkgsums` to pin the SHA-256 checksums for the .dmg and .nupkg archives.
sha256sums=(
  'SKIP'
  'SKIP'
  'SKIP'
  'SKIP'
)

prepare() {
  export PATH="/usr/bin:$PATH"
  cd "$srcdir/$pkgname"

  git submodule init
  git config submodule.vendor/zadark.url "$srcdir/zadark"
  git -c protocol.file.allow=always submodule update

  mkdir -p temp
  ln -sf "$srcdir/ZaloSetup-universal-${pkgver}.dmg" "temp/ZaloSetup-universal-${pkgver}.dmg"
  ln -sf "$srcdir/microsoft.ml.onnxruntime.${_onnx_ver}.nupkg" "temp/microsoft.ml.onnxruntime.${_onnx_ver}.nupkg"

  cargo fetch --locked --target "$(rustc -vV | sed -n 's/host: //p')"
}

build() {
  export PATH="/usr/bin:$PATH"
  # Avoid -C target-cpu=native / +fma from makepkg.conf breaking jixel 0.5.16 (E0133).
  unset RUSTFLAGS
  cd "$srcdir/$pkgname"

  export ELECTRON_SKIP_BINARY_DOWNLOAD=1
  export ZALO_VERSION="$pkgver"
  export ZADARK_VERSION="$_zadark_ver"
  export CHECK_VERSIONS=skip
  export npm_config_cache="$srcdir/npm-cache"

  npm_config_build_from_source=sqlite3 npm_config_napi_build_version=6 \
    npm ci --prefer-offline --no-audit
  npm run ts:build
  # Downloads optional Windows OCR installer, builds ZaDark assets, extracts Zalo,
  # compiles Rust native addons/engines, applies Linux patches, and cleans unused files.
  npm run main:setup
  # Applies ZaDark to app/, writes build-info.json, and updates package.json version.
  npm run integrate-zadark
}

package() {
  cd "$srcdir/$pkgname"

  local _appdir="$pkgdir/usr/lib/$pkgname"
  install -dm755 "$_appdir" "$_appdir/build"

  install -Dm644 package.json "$_appdir/package.json"
  install -Dm644 build/main.js "$_appdir/build/main.js"
  cp -a build/plugins "$_appdir/build/"
  cp -a assets "$_appdir/"
  cp -a app "$_appdir/"

  # Match package.json's extraFiles filter (!node_modules, !package-lock.json).
  rm -rf "$_appdir/app/node_modules" "$_appdir/app/package-lock.json"

  install -dm755 "$pkgdir/usr/bin"
  cat > "$pkgdir/usr/bin/zalo" <<EOF
#!/usr/bin/env bash
set -euo pipefail

flags=()
flags_file="\${XDG_CONFIG_HOME:-\$HOME/.config}/zalo-flags.conf"
if [[ -f "\$flags_file" ]]; then
  while IFS= read -r line || [[ -n "\$line" ]]; do
    line="\${line%%#*}"
    [[ -z "\${line//[[:space:]]/}" ]] && continue
    read -r -a line_flags <<< "\$line"
    flags+=("\${line_flags[@]}")
  done < "\$flags_file"
fi

exec $_electron /usr/lib/$pkgname "\${flags[@]}" "\$@"
EOF
  chmod 755 "$pkgdir/usr/bin/zalo"

  install -Dm644 /dev/stdin "$pkgdir/usr/share/applications/zalo.desktop" <<'EOF'
[Desktop Entry]
Name=Zalo
Comment=Unofficial port of Zalo messaging application for Linux systems
Exec=/usr/bin/zalo %U
Terminal=false
Type=Application
Icon=zalo
StartupWMClass=zalo
Categories=Network;InstantMessaging;Chat;
MimeType=x-scheme-handler/zalo;
EOF

  install -Dm644 assets/icon.svg "$pkgdir/usr/share/icons/hicolor/scalable/apps/zalo.svg"
  if [[ -f app/pc-dist/favicon-512x512.png ]]; then
    install -Dm644 app/pc-dist/favicon-512x512.png "$pkgdir/usr/share/icons/hicolor/512x512/apps/zalo.png"
  fi

  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
