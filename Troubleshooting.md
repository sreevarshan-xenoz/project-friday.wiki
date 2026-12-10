> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Troubleshooting

Tell FRIDAY what's wrong, for example `friday ask "my wifi keeps dropping"`, `"why is my disk full"` or `"troubleshoot my sound"`. FRIDAY looks before it answers: it runs diagnostic commands that only read, such as `nmcli device status`, `journalctl -b -p err`, `df -h` and `wpctl status` (on Windows: `ipconfig`, `Get-NetAdapter`, `Test-NetConnection`). It reads what they print and answers with what it found, in up to four rounds.

A fixed list decides which commands may run, not the AI. Each command may only take the options on its list, so ones that print secrets (saved Wi-Fi passwords, a process's environment) or read a file they're given are refused too. Nothing that changes your system runs here: no restarts, no installs, no `sudo`, no reading your files or keys. When the fix needs such a command, FRIDAY tells you what it is so you can run it yourself, or say `friday ask "run <command>"`, which asks you first. Command output has secrets masked before it goes to your AI provider. `FRIDAY_DIAGNOSE=0` turns troubleshooting off.

A FRIDAY key that does nothing, or does something else too, is often bound twice. `friday doctor` warns when another Hyprland bind has one of FRIDAY's keys, and `friday keys conflicts` names what else it runs (switch: `friday feature key-check off`). On Windows the tray already falls back to another key when one is taken, such as Ctrl+Alt+Y for Win+Y.
