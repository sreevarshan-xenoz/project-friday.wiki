> Generated from README.md on dev. Edit that file in the repo, not this page.

# Install

**FRIDAY OS: the full experience.** A complete Arch-based desktop with FRIDAY built in: FRIDAY Shell (the bar, the answer card, settings and the pets), Hyprland or niri, and a first-login tour that walks you through it.

1. Download `friday-os-<version>-x86_64.iso` (about 1.9 GB) from the [latest release](https://github.com/sreevarshan-xenoz/project-friday/releases/latest), and check it against `SHA256SUMS` ([how](https://github.com/sreevarshan-xenoz/project-friday/blob/dev/docs/VERIFY.md)).
2. Write it to a USB stick with your usual tool (Ventoy, balenaEtcher or `dd`), or boot it in a virtual machine first to try it.
3. Boot it and follow the installer: disk (it can install **alongside Windows**), keyboard, your name and password, optional disk encryption, desktop and look, then your AI (free models, or paste a key). It needs a UEFI computer. The Apps step also offers riff, a music player: it is ticked by default, downloaded from its own release, checked against a pinned checksum during setup (it is not on the ISO), opens in the tray at login unless you untick that line (or turn the `riff-autostart` switch off later in Settings, Features), and updates itself.

**Already on Arch Linux?** Install just FRIDAY from the AUR. `friday` builds the latest release; `friday-git` builds the newest development code, which may be unfinished.

```bash
yay -S friday                # or paru -S friday; use friday-git for the newest code
systemctl --user enable --now friday-linux-daemon
friday doctor                # checks that everything works
```

**Other Linux distros (x86_64 only):** download `friday-linux-x86_64-<version>.tar.gz` from the [latest release](https://github.com/sreevarshan-xenoz/project-friday/releases/latest) (not distro-signed; check it with `SHA256SUMS` and `SHA256SUMS.sig`, [how](https://github.com/sreevarshan-xenoz/project-friday/blob/dev/docs/VERIFY.md)). Unpack it and run `./friday/install.sh` (installs into `~/.local` with no `sudo`, or pass `--prefix <dir>`); run `./friday/uninstall.sh` to remove it.

**Windows 10 or 11:** download `FRIDAY-<version>-x64.msi` from the [latest release](https://github.com/sreevarshan-xenoz/project-friday/releases/latest) and run it. It installs just for you (no administrator rights) and starts from the tray. The installer is not code-signed yet, so Microsoft Defender or SmartScreen may warn ("unknown publisher", or a wrong malware guess). Anyone can check the file: compare its hash with the line in the release's `SHA256SUMS` (in PowerShell, `Get-FileHash .\FRIDAY-<version>-x64.msi -Algorithm SHA256`, or `certutil -hashfile FRIDAY-<version>-x64.msi SHA256`; [more](https://github.com/sreevarshan-xenoz/project-friday/blob/dev/docs/VERIFY.md)), and when the release notes end with "Scan reports", they link the VirusTotal results for the installer. See [Code signing policy](https://github.com/sreevarshan-xenoz/project-friday#code-signing-policy).

Then press the key. More install detail, updates and the signed package repository are in [the reference](Reference#installation). Using a coding agent? Tell it to follow [INSTALL_FOR_AGENTS.md](https://github.com/sreevarshan-xenoz/project-friday/blob/dev/INSTALL_FOR_AGENTS.md): it asks you before anything that needs admin rights.
