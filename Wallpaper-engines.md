> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Wallpaper engines

On FRIDAY OS, `swaybg` draws the desktop wallpaper by default (`friday wallpaper`). You can switch to [skwd-wall](https://github.com/liixini/skwd-wall) (MIT), an optional animated/interactive wallpaper engine: it is a beta packaged on the AUR (`skwd-wall-v2-bin` and `skwd-lens-bin`; install with `yay -S skwd-wall-v2-bin skwd-lens-bin` or choose it in the installer) and runs unmodified via `skwd-walld.service`.

- Switch engines with `friday wallpaper engine skwd` or `friday wallpaper engine swaybg` (`friday wallpaper engine status` shows the current engine and whether the skwd programs and service are installed).
- With the `skwd` engine active, `friday wallpaper pick` (or Super+Alt+W) opens `skwd-wall-v2` to pick a wallpaper; with `swaybg`, `friday shell wallpaper` (Super+Ctrl+T) or `friday wallpaper <image>` sets it.
- The lock screen (`friday lock`, hyprlock) always uses FRIDAY's static wallpaper in `shell.json`, whichever engine draws the desktop.
- `skwd-wall` can browse and fetch wallpapers from Wallhaven and Steam, only when you open those tabs yourself in its UI; FRIDAY never makes those requests and `friday sent` (FRIDAY's network log) does not see them.
- `friday feature skwd-wall off` turns the skwd-wall integration off and forces the `swaybg` engine.
