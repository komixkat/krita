# Modifications to this fork

This is a fork of KDE/krita (https://github.com/KDE/krita, upstream:
https://invent.kde.org/graphics/krita), distributed under the same license
as the original — GNU GPLv3, see COPYING. Individual files retain their
original SPDX license headers.

Per GPLv3 section 5(a), modified files must carry a notice stating they
were changed and when. The custom splash changes are applied to upstream
sources at **build time** from
[`.github/patches/custom-splash.patch`](./.github/patches/custom-splash.patch);
the tracked upstream source files are otherwise kept pristine so weekly
syncs do not conflict.

## 2026-08-15 — Configurable splash screen

**Changed by:** komixkat
**Applied to:** `libs/ui/kis_splash_screen.cpp`

`KisSplashScreen` checks for a user-supplied image at `$KRITA_CUSTOM_SPLASH`
or `<config dir>/custom_splash.png` before falling back to the compiled-in
splash resource.

## 2026-11-28 — Random splash screens and faster builds

**Changed by:** komixkat
**Applied to:**

- `libs/ui/kis_splash_screen.cpp` and `kis_splash_screen.h` — one splash image
  is picked at random per launch, in this order: `$KRITA_CUSTOM_SPLASH`, all
  png/jpg/jpeg/webp files in `<config dir>/splashes/` plus
  `<config dir>/custom_splash.png`, the images bundled under `:/splash/custom/`,
  then upstream's regular splash selection. The choice is cached per session so
  the startup splash, About dialog and Android splash agree. A new
  `Source::creditText` field carries the credit verbatim: bundled images show
  "Screenshot by komixkat", user images use the first line of
  `<config dir>/splashes/credit.txt`, and `$KRITA_CUSTOM_SPLASH` shows none.
- `krita/data/splash/splash.qrc` and `krita/data/splash/custom/*.jpg` — seven
  new splash images compiled into the `krita` executable. The last-resort
  fallback `electrichearts_20250824A_kiki_4K.png` is unchanged, and upstream's
  `corpo1.jpg` entry is kept.
- `.github/workflows/build-package.yml` — skip builds when nothing relevant
  changed, build with paru from a pinned fork commit, restore/save ccache,
  disable LTO and debug info, keep the ccache alive midweek.
- `README.md` — document the new behavior.

## 2026-12-22 — Sync and build hardening

**Changed by:** komixkat

- `libs/ui/kis_splash_screen.cpp`, `libs/ui/kis_splash_screen.h` and
  `krita/data/splash/splash.qrc` are restored to upstream content. The splash
  customization now lives in `.github/patches/custom-splash.patch` and is
  applied with `git apply --3way` from a `prepare()` step injected into the
  AUR `PKGBUILD` by the build workflow. Seven JPEGs remain fork-only files in
  `krita/data/splash/custom/`.
- `.github/workflows/build-package.yml` verifies the patch applies before
  building, treats `.github/patches/` as build-relevant when deciding whether
  to rebuild, and fails loudly if the AUR `PKGBUILD` gains a conflicting
  `prepare()` function.
- `.github/workflows/sync-upstream.yml` preserves this fork's `README.md`
  verbatim on every upstream merge, and reports any other conflicts as an
  Actions annotation plus a job summary instead of filing an issue. The
  `issues: write` permission is no longer needed.

The exact source diff is in `.github/patches/custom-splash.patch`; the older
`custom-splash.patch` described only the first change and was stale, so it
was removed. Apart from the fork-specific files listed above and the packaging
workflows, the tree tracks upstream `master`.
