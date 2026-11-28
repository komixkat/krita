<p align="center">
  <img src="https://krita.org/images/hero-image-50.webp" alt="Krita" width="100%">
</p>

# krita, with a custom splash screen

This is a fork of [Krita](https://krita.org), the free and open source digital painting app. The only difference from upstream: the splash screen (the Kiki artwork you see on launch) can be swapped for any image you want, without recompiling. This build also bundles seven splash images and picks one at random on each launch.

Built for Arch Linux via GitHub Actions. See [`NOTICE-CUSTOM-SPLASH.md`](./NOTICE-CUSTOM-SPLASH.md) for what changed. The exact diffs are in the git history.

## Install

Add this repo to `/etc/pacman.conf`:

```
[komixkat]
SigLevel = Optional TrustAll
Server = https://github.com/komixkat/krita/releases/download/rolling
```

Then:

```
sudo pacman -Sy
sudo pacman -S krita-git
```

New builds land here weekly and show up in a normal `sudo pacman -Syu`, no manual downloads needed.

## Usage

### Your own splash images

Put any png, jpg, jpeg or webp files in `~/.config/krita/splashes/` and Krita picks one at random on each launch:

```
mkdir -p ~/.config/krita/splashes
cp your_image.png ~/.config/krita/splashes/
```

To show a credit line at the bottom right of the splash, create `~/.config/krita/splashes/credit.txt`; only its first line is used. Without that file there is no credit. A single legacy `~/.config/krita/custom_splash.png` is also still accepted.

User images override the bundled ones. When the user folder is empty, the seven images bundled in `krita/data/splash/custom/` are used instead and show the credit "Screenshot by komixkat". If neither is available, the stock Krita splash is used.

### One-off splash

Launch with a single image, with no credit:

```
KRITA_CUSTOM_SPLASH=/path/to/image.png krita
```

### No splash

```
NOSPLASH=1 krita
```

## License

GPLv3, same as upstream. See [`COPYING`](./COPYING).
