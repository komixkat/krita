# Modifications to this fork

This is a fork of KDE/krita (https://github.com/KDE/krita, upstream:
https://invent.kde.org/graphics/krita), distributed under the same license
as the original — GNU GPLv3, see COPYING. Individual files retain their
original SPDX license headers.

Per GPLv3 section 5(a), modified files must carry a notice stating they
were changed and when:

## 2026-08-15 — Configurable splash screen

**Files changed:** `libs/ui/kis_splash_screen.cpp`
**Changed by:** komixkat
**What changed:** `KisSplashScreen::getImageSource()` checks for a
user-supplied image at `$KRITA_CUSTOM_SPLASH` or
`<config dir>/custom_splash.png` before falling back to the compiled-in
splash resource.

## 2026-11-28 — Random splash screens and faster builds

**Changed by:** komixkat
**Files changed:**

- `libs/ui/kis_splash_screen.cpp` — `getImageSource()` now picks one image at
  random per launch, in this order: `$KRITA_CUSTOM_SPLASH`, all png/jpg/jpeg/webp
  files in `<config dir>/splashes/` plus `<config dir>/custom_splash.png`, the
  images bundled under `:/splash/custom/`, then the stock Krita splash. The
  choice is cached per session so the startup splash and About dialog agree.
  Bundled images show the credit "Screenshot by komixkat"; user images can set
  a credit via the first line of `<config dir>/splashes/credit.txt`.
- `krita/data/splash/splash.qrc` and `krita/data/splash/custom/*.jpg` — seven
  new splash images compiled into the `krita` executable. The last-resort
  fallback `electrichearts_20250824A_kiki_4K.png` is unchanged.
- `.github/workflows/build-package.yml` — skip builds when nothing relevant
  changed, build with paru from a pinned fork commit, restore/save ccache,
  disable LTO and debug info, keep the ccache alive midweek.
- `README.md` and this notice — document the new behavior.

The exact diffs are available in the git history. The old
`custom-splash.patch` described only the first change and was stale, so it
has been removed.

No other files in this tree have been modified from upstream.
