> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# AI companion (optional, Linux)

`friday companion` is an optional, default-off add-on (`friday feature ai-companion on`) that lets you install and run opt-in desktop companions under `~/.local/share/friday/<name>`. They run in your terminal on demand and may run even when FRIDAY's private mode is on; FRIDAY never starts them from the daemon or at login.

| Name | What it is | Size | Licence | Online or local | Notes |
|---|---|---|---|---|---|
| `riko` (default) | [Riko](https://github.com/rayenfeng/riko_project), push-to-talk voice companion with a VRM avatar in the browser | source tarball + `uv` deps | MIT | online (OpenAI, and Fish Audio unless a local voice is set up) using your keys in `~/.local/share/friday/riko/.env` | needs [`uv`](https://docs.astral.sh/uv/); FRIDAY never reads, prints, copies, or logs `.env` |
| `airi` | [Project AIRI](https://github.com/moeru-ai/airi), desktop AI companion | ~583 MB (`v0.15.4` AppImage) | MIT | may use online services | needs FUSE for AppImages; it may update itself; the pin only covers what friday downloaded |
| `utsuwa` | [Utsuwa](https://github.com/JuiceBoxxGames/utsuwa), desktop AI companion | ~153 MB (`v0.22.0` AppImage) | AGPL-3.0 | may use online services | needs FUSE for AppImages; it may update itself; the pin only covers what friday downloaded |
| `vtuber` | [Open-LLM-VTuber](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) | docs link only (not downloaded) | see upstream (frontend forbids repackaging) | online or local per upstream setup | `friday companion install vtuber` only prints the upstream link (`uv sync` per its README); FRIDAY does not install, run, or update it |

Usage: `friday companion [install|start|stop|remove|status] [riko|airi|utsuwa|vtuber]` (the name defaults to `riko`; `friday companion status` with no name lists all four). Run `friday companion install <name>` to fetch the pinned, checksum-verified build, `friday companion start <name>` to run it in the foreground, `friday companion stop <name>` to stop only its recorded PID, and `friday companion remove <name>` to delete its folder; `friday feature ai-companion off` turns the switch back off.
