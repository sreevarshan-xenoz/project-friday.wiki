> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# How is my computer doing?

Ask "how is my computer doing", "is my system healthy" or "why is my laptop so slow". FRIDAY looks (read-only) at
failed services, this boot's errors, disk, memory, load and battery (on Windows: disks, memory, uptime, battery,
stopped automatic services and this boot's critical errors), says in plain words what is wrong and the one safest
fix, and never runs a fix unless you ask. `friday doctor` checks FRIDAY itself. `friday-ctl check [--json]` (Windows: Settings → Health & updates, "Check my setup"; switch: `setup-check`) checks whether FRIDAY's daemon, AI, desktop/host, voice, and state folder are ready. `friday-ctl check --pass` adds the version, the system's name and build, RAM, the GPU's make and memory, whether there is a battery and what the FRIDAY programs use in memory: counts and versions only, to paste back after a real-hardware pass (`docs/HARDWARE-PASS-2026-12-15.md`).
