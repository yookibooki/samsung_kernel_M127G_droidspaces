# Droidspaces kernel for Samsung Galaxy M12 (SM-M127G)

Droidspaces/LXC-enabled kernel for the Galaxy M12 (SM-M127G, Exynos 850) running stock One UI Android 13 (`M127GXXS9DXJ1`).

## Downloads ([Releases](https://github.com/yookibooki/samsung_kernel_M127G_droidspaces/releases))

- `Droidspaces-Magisk-Samsung-M127G-4.19.172.tar` — flashable `boot.img` (BOOT partition only, flash with Odin or heimdall)
- `kernel_M127G_src.tar.gz` — the exact source tree used for this build

## Build

- **Base:** Samsung's official 4.19.172 M12 kernel source, `exynos850-m12nsxx_defconfig`
- **Patches:** [`patches/`](patches/) — the two upstream Droidspaces patches by [@ravindu644](https://github.com/ravindu644)
- **Toolchain:** ZyC clang 14.0.6
- **Packaging:** unpack stock `boot.img` (from `AP_M127GXXS9DXJ1`) with `magiskboot`, replace the kernel image, repack. Ramdisk is stock plus Magisk 31.1 (`init` → magiskinit); DTB unchanged.

## Status

- Working on stock `M127GXXS9DXJ1`, Magisk 31.1 root, Droidspaces Daemon mode.
- GPU acceleration: VirGL works (tested with glxgears through Termux:X11). Turnip is not applicable (Mali).

## Credits

- [@ravindu644](https://github.com/ravindu644) — Droidspaces project and kernel patches
- Samsung Electronics — kernel source
