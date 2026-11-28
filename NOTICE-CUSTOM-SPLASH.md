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
**What changed:** `KisSplashScreen` checks for a user-supplied image at
`$KRITA_CUSTOM_SPLASH` or `<config dir>/custom_splash.png` before falling
back to the compiled-in splash resource.

## 2026-11-28 — Random splash screens and faster builds

**Changed by:** komixkat
**Files changed:**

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
- `.github/workflows/sync-upstream.yml` — allow the conflict-notification step
  to file an issue (`issues: write`).
- `README.md` and this notice — document the new behavior.

The exact diffs are available in the git history. The old
`custom-splash.patch` described only the first change and was stale, so it
has been removed.

Apart from the fork-specific files listed above and the packaging workflows,
the tree tracks upstream `master`.
