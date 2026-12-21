# Sources correspondantes des bibliothèques natives — Vetro Android

> **Date de vérification** : 2026-12-22  
> **Cible binaire auditée** : `Vetro Android` `1.22.3` et `1.23.x` (`media_kit_libs_android_video` `1.3.8`, release `media-kit/libmpv-android-video-build` **`v1.1.7`**, variante `default`, `libmpv.so` compilé en **LGPLv3** sur `arm64-v8a`, `armeabi-v7a` et `x86_64`).  
> **Identité de `libmpv.so` entre `1.22.3` et `1.23.x`** (SHA-256 vérifiés sur les APK et l'AAB) :
> - `arm64-v8a` (`12 369 680` o) : `adf83fde58a9f6751ce6e83b9b187f651425d53ec0e20da04deb8dfb4aa775e1`
> - `armeabi-v7a` (`11 746 532` o) : `8aa2b23d16d941a8d685b8eb995b1cb31677ed3e28c55c776954eb1618ab1a2e`
> - `x86_64` (`15 816 336` o) : `f030e9a1a4d4664e89d7160a3d4528cd5875ee023ff6262e16e95aac28ffaec5`

---

## 1. Dépôt de build et scripts de compilation

- **Dépôt** : https://github.com/media-kit/libmpv-android-video-build/tree/v1.1.7
- **Tag** : `v1.1.7` (licence MIT pour les variantes `default` et `full`)
- **Archive téléchargée** : `libmpv-android-video-build-v1.1.7.tar.gz` (`74 045` o)
- **URL officielle** : https://github.com/media-kit/libmpv-android-video-build/archive/refs/tags/v1.1.7.tar.gz
- **SHA-256** : `6624ea32232f7a8d6d07ab7a7bc7b42c16f85fc50c4e3ecfd174b52636d9252a`
- **Scripts de compilation utilisés pour la variante `default`** :
  - `buildscripts/bundle_default.sh` : https://github.com/media-kit/libmpv-android-video-build/blob/v1.1.7/buildscripts/bundle_default.sh
  - `buildscripts/include/depinfo.sh` : https://github.com/media-kit/libmpv-android-video-build/blob/v1.1.7/buildscripts/include/depinfo.sh
  - `buildscripts/include/download-deps.sh` : https://github.com/media-kit/libmpv-android-video-build/blob/v1.1.7/buildscripts/include/download-deps.sh
  - `buildscripts/flavors/default.sh` : https://github.com/media-kit/libmpv-android-video-build/blob/v1.1.7/buildscripts/flavors/default.sh
  - `buildscripts/scripts/mpv.sh` : https://github.com/media-kit/libmpv-android-video-build/blob/v1.1.7/buildscripts/scripts/mpv.sh
  - `buildscripts/scripts/libass.sh` : https://github.com/media-kit/libmpv-android-video-build/blob/v1.1.7/buildscripts/scripts/libass.sh
  - `buildscripts/patch.sh` : https://github.com/media-kit/libmpv-android-video-build/blob/v1.1.7/buildscripts/patch.sh
- **Patches appliqués au build `default`** (inclus dans l'archive `libmpv-android-video-build-v1.1.7.tar.gz`) :
  - `buildscripts/patches/mpv/mpv_lavc_set_java_vm.patch`
  - `buildscripts/patches/ffmpeg/dash_base_url_escape.patch`
  - `buildscripts/patches/ffmpeg/hls_mp4_seek.patch`
- **Artefacts `.jar` consommés par `media_kit_libs_android_video` `1.3.8`** (`android/build.gradle`) :
  - `https://github.com/media-kit/libmpv-android-video-build/releases/download/v1.1.7/default-arm64-v8a.jar` (MD5 `83df25b61193af8fa815e373143ac9af`)
  - `https://github.com/media-kit/libmpv-android-video-build/releases/download/v1.1.7/default-armeabi-v7a.jar` (MD5 `22e21526fefc0a2b8f17adbec9f57590`)
  - `https://github.com/media-kit/libmpv-android-video-build/releases/download/v1.1.7/default-x86_64.jar` (MD5 `6fa26bf0459b11f1c0b0dbc29e5b940d`)

---

## 2. Archives sources exactes téléchargées

Toutes les archives ci-dessous ont été téléchargées depuis les dépôts amont officiels, vérifiées non-HTML (en-têtes magiques gzip/xz/bzip2 et taille) et contrôlées par `sha256sum -c SHA256.txt` (11 OK, aucun avertissement) le **2026-12-22**.

| Bibliothèque | Version / commit exact | Licence | Fichier archive | Taille (o) | URL officielle | SHA-256 |
|---|---|---|---|---:|---|---|
| **Build media-kit** | `v1.1.7` | MIT (`default`/`full`) | `libmpv-android-video-build-v1.1.7.tar.gz` | `74 045` | https://github.com/media-kit/libmpv-android-video-build/archive/refs/tags/v1.1.7.tar.gz | `6624ea32232f7a8d6d07ab7a7bc7b42c16f85fc50c4e3ecfd174b52636d9252a` |
| **mpv (`libmpv`)** | `v0.36.0-549-g78d43740f5` (`78d43740f52db817d98bcf24fb30a76ab6fa13ff`) | LGPL-2.1-or-later (combiné LGPL-3.0-or-later) | `mpv-78d43740f52db817d98bcf24fb30a76ab6fa13ff.tar.gz` | `3 399 318` | https://github.com/mpv-player/mpv/archive/78d43740f52db817d98bcf24fb30a76ab6fa13ff.tar.gz | `678889728708141e97d283b2a7ef9953aa3102127a4c2aacefaf1adcb211915d` |
| **FFmpeg** | `n6.0` (`Lavc60.3.100`, `Lavf60.3.100`) | LGPL-3.0-or-later (`--disable-gpl --disable-nonfree --enable-version3`) | `FFmpeg-n6.0.tar.gz` | `14 740 700` | https://github.com/FFmpeg/FFmpeg/archive/refs/tags/n6.0.tar.gz | `9a1fa94608300e835bf89bdfcd7d77deceba67bff3494f609816f84bd69a459e` |
| **libass** | `0.17.1` (`e8ad72accd3a84268275a9385beb701c9284`) | ISC | `libass-0.17.1.tar.xz` | `403 160` | https://github.com/libass/libass/releases/download/0.17.1/libass-0.17.1.tar.xz | `f0da0bbfba476c16ae3e1cfd862256d30915911f7abaa1b16ce62ee653192784` |
| **FriBidi** | `1.0.12` | LGPL-2.1-or-later | `fribidi-1.0.12.tar.xz` | `1 154 912` | https://github.com/fribidi/fribidi/releases/download/v1.0.12/fribidi-1.0.12.tar.xz | `0cd233f97fc8c67bb3ac27ce8440def5d3ffacf516765b91c2cc654498293495` |
| **FreeType** | `2.13.0` (`VER-2-13-0`) | FTL (FreeType License) / GPL-2.0-or-later | `freetype-VER-2-13-0.tar.gz` | `2 494 186` | https://gitlab.freedesktop.org/freetype/freetype/-/archive/VER-2-13-0/freetype-VER-2-13-0.tar.gz | `a683f1091aee95d2deaca9292d976f87415610b8ae1ea186abeebcb08e83ab12` |
| **HarfBuzz** | `7.2.0` | MIT (Old MIT) | `harfbuzz-7.2.0.tar.xz` | `18 716 956` | https://github.com/harfbuzz/harfbuzz/releases/download/7.2.0/harfbuzz-7.2.0.tar.xz | `fc5560c807eae0efd5f95b5aa4c65800c7a8eed6642008a6b1e7e3ffff7873cc` |
| **dav1d** | `1.2.0` (`1.2.0-0-g676a864`) | BSD-2-Clause | `dav1d-1.2.0.tar.bz2` | `1 013 171` | https://code.videolan.org/videolan/dav1d/-/archive/1.2.0/dav1d-1.2.0.tar.bz2 | `05cedc43127e00a86c68b8a49a5f68e2dc22b9baa10b1e12a5e3bc5b37876a6b` |
| **Mbed TLS** | `3.4.0` (`v3.4.0`) | Apache-2.0 OR GPL-2.0-or-later | `mbedtls-v3.4.0.tar.gz` | `4 892 512` | https://github.com/Mbed-TLS/mbedtls/archive/refs/tags/v3.4.0.tar.gz | `1b899f355022e8d02c4d313196a0a16af86c5a692456fa99d302915b8cf0320a` |
| **libxml2** | `2.10.3` (`v2.10.3`) | MIT | `libxml2-v2.10.3.tar.gz` | `3 805 119` | https://gitlab.gnome.org/GNOME/libxml2/-/archive/v2.10.3/libxml2-v2.10.3.tar.gz | `497f12e34790d407ec9e2a190d576c0881a1cd78ff3c8991d1f9e40281a5ff57` |
| **media-kit-android-helper** | `42054e5d479f39ccbb0ae604862e2bcaf59b74c2` | MIT | `media-kit-android-helper-42054e5d479f39ccbb0ae604862e2bcaf59b74c2.tar.gz` | `1 391 851` | https://github.com/media-kit/media-kit-android-helper/archive/42054e5d479f39ccbb0ae604862e2bcaf59b74c2.tar.gz | `53ea71476d1cbc9a5d63d4898c6b027af4ccb6525800c7b42e267e6128652423` |

---

## 3. Notes sur les éléments non archivés et contrôles effectués

- **`zlib` (`1.2.12`)** : chaîne présente dans `libmpv.so` (`1.2.12 Copyright 1995-2022 Jean-loup Gailly` / `Mark Adler`). Vérification `llvm-readelf -d libmpv.so` : `libz.so` n'apparaît **pas** dans les entrées `NEEDED` (`libm.so`, `libandroid.so`, `libOpenSLES.so`, `libEGL.so`, `libdl.so`, `libc.so` uniquement). `zlib` `1.2.12` est donc lié statiquement depuis le sysroot du NDK Android (licence permissive **Zlib**). Non listé dans `download-deps.sh`, donc non archivé séparément.
- **Sous-modules `libxml2`** : contrôle effectué sur `libxml2-v2.10.3.tar.gz` (`tar -tf`) — aucun fichier `.gitmodules` présent dans l'archive (pas de sous-module Git externe requis pour ce tag).
- **Google ML Kit (`libbarhopper_v3.so`, `assets/mlkit_barcode_models/*.tflite`)** : composant propriétaire Google (conditions : https://developers.google.com/ml-kit/terms, consulté le 2026-12-22). Aucune source correspondante à redistribuer.

---

## 4. Textes de licences embarqués hors ligne dans l'app (`vetro_android/assets/licenses/`)

- `GPL-3.0.txt` (`35 149` o, SHA-256 `3972dc9744f6499f0f9b2dbf76696f2ae7ad8af9b23dde66d6af86c9dfb36986`) — https://www.gnu.org/licenses/gpl-3.0.txt
- `LGPL-3.0.txt` (`7 652` o, SHA-256 `e3a994d82e644b03a792a930f574002658412f62407f5fee083f2555c5f23118`) — https://www.gnu.org/licenses/lgpl-3.0.txt
- `libass-COPYING.txt` (`755` o, SHA-256 `f7e30699d02798351e7f839e3d3bfeb29ce65e44efa7735c225464c4fd7dfe9c`) — extrait tel quel de `libass-0.17.1.tar.xz` (`libass-0.17.1/COPYING`)
- `dav1d-COPYING.txt` (`1 317` o, SHA-256 `b327887de263238deaa80c34cdd2ff3e0ba1d35db585ce14a37ce3e74ee389e9`) — extrait tel quel de `dav1d-1.2.0.tar.bz2` (`dav1d-1.2.0/COPYING`)
- `libxml2-Copyright.txt` (`1 289` o, SHA-256 `c5c63674f8a83c4d2e385d96d1c670a03cb871ba2927755467017317878574bd`) — extrait tel quel de `libxml2-v2.10.3.tar.gz` (`libxml2-v2.10.3/Copyright`)
- `mbedtls-LICENSE.txt` (`11 358` o, SHA-256 `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30`) — extrait tel quel de `mbedtls-v3.4.0.tar.gz` (`mbedtls-3.4.0/LICENSE`) ; mention de droits d'auteur relevée dans les sources (`include/mbedtls/ssl.h`) : `Copyright The Mbed TLS Contributors`
- `androidx-LICENSE.txt` (`10 175` o, SHA-256 `809fa1ed21450f59827d1e9aec720bbc4b687434fa22283c6cb5dd82a47ab9c0`) — extrait tel quel de l'APK (`META-INF/androidx/annotation/annotation/LICENSE.txt`, Apache-2.0)
- `hlsjs-LICENSE.txt` (`1 338` o, SHA-256 `ca8773cf798c7ed997d4dd7c8e23c348699f8d5b7462636694cc14de6cda12db`) — https://raw.githubusercontent.com/video-dev/hls.js/v1.4.10/LICENSE
- `nosleep-LICENSE.txt` (`1 074` o, SHA-256 `175c95ad096cc498fc1dd017fba6cb36cbc9b3c8b01aff55d8e175fd053c5501`) — https://raw.githubusercontent.com/richtr/NoSleep.js/v0.12.0/LICENSE
