> Generated from docs/Security.md and docs/USING.md on dev. Edit those files in the repo, not this page.

# Privacy and security

## Privacy

- `friday sent` lists what left this computer: which provider, text or
  screenshot, how many secrets were masked first. Keys, passwords and tokens in
  what you send are masked before sending.
- `friday feature first-send-preview on` (off until you turn it on) shows you the exact request the first time FRIDAY would send anything to a new AI provider host (a provider and a host it has not sent to before), and waits for you. It shows the method and address (a password or key in the address is masked), the headers (a key or token only by its last four characters), and the body as it goes: your question and everything added to it, with a screenshot or other attachment listed by kind and size instead of its bytes. It appears as the usual FRIDAY card (Run sends it, Cancel sends nothing; the question is asked again once you say Run), and at a terminal `friday ask` shows it there and asks y/N. After a yes that host is remembered (its name and the first time, never any words), and it is not shown again. `friday privacy providers` lists the hosts you allowed and `friday privacy providers forget <host>` makes the next request to one show again (you, at a terminal). What it never does: it never keeps the request text (not in a log, `friday sent` or the remembered list; it sits in FRIDAY's state file only while the card waits), never asks about a model running on this computer, and never asks on behalf of a script (`friday ask --json`), a standing task, a mission or a coding agent: there is no one to ask, so that request is not sent and the next provider is tried. Two providers are not raced against each other (the faster-answer hedge) until both are allowed. The card shows the request as built for that ask; when you say Run the question is asked again and rebuilt, so a line such as the conversation so far can differ. Only requests that carry your question count (not a list of models or a health check). On Windows the tray shows the same card for it, but the switch and `friday privacy` are not on Windows yet.
- `friday trace [ask-id|last]` shows what one past ask sent, to whom (host only, never keys or text), byte sizes and stage timings (`friday feature trace off` turns it off).
- `friday private on` answers with a local model (Ollama) and sends nothing; it also starts no coding agent, since an agent sends the folder's code to its own AI.
- `friday app-context off` stops sending the app name and window title.
- The panic switch, Super+Ctrl+Shift+Escape (or `friday panic on`), stops everything FRIDAY does on its own at once: coding agents, goals and standing tasks (the daemon), "hey Friday", screen recall, clips, captions, watches, speech and listening. They stay off, after a restart too, until you press it again or run `friday panic off`, which starts again only what was running. Super+Ctrl+Escape still just cancels the current goal. Linux; switch: `friday feature panic-key off`.
- `friday panic drill` (or **Test the kill switch** on Settings → Health) is a dry run of the panic switch: it prints each part, what would stop right now, and whether it is reachable, without stopping or changing anything (`friday feature panic-drill off` turns it off).
- From a mail or chat app (Thunderbird, Outlook, Signal, Discord, Slack…), the ask box says the text goes to your AI provider first; with a local model it stays on this computer. Your own list: `~/.config/friday/sensitive-windows`; turn off with `friday feature sensitive-warn off`.
- `friday export <folder>` writes what FRIDAY has stored about you (memory notes, your getting-to-know answers, saved answers and the question history) as one readable Markdown file, `friday-export.md`, in that folder. The folder must be empty or not exist yet; it refuses anything else, and never overwrites. Settings, `friday.env`, keys, receipts, screen context and device data are not read, and the value of any configured key or password is blanked wherever it appears. Nothing is sent anywhere. `friday feature readable-export off` turns it off.
- `friday forget` shows what FRIDAY keeps (counts only) and wipes it:
  `friday forget answers|sent|memory|all`.
- `friday uninstall` reports what FRIDAY keeps on this computer (your state, config, and data folders with sizes, file counts, and what each holds) along with the exact commands to export your data first (`friday export`), remove the FRIDAY program (`sudo pacman -R friday` or `friday-git`, or your installer), or delete your FRIDAY data (`friday uninstall --purge`) without removing anything itself (`friday feature uninstall-report off` turns the report off). Passing `--purge` stops the user daemon and deletes only those three folders inside your home directory after you type `delete my FRIDAY data` (or pass `--yes` explicitly, which is refused when run by an agent via `FRIDAY_AGENT` or `FRIDAY_STANDING=1`); it never removes system files, packages, documents, backups, or browser profiles and never uses `sudo`.

On Windows, uninstalling keeps your data by default (pass `REMOVEDATA=1` to `msiexec /x` to also remove `%LOCALAPPDATA%\friday` and `%APPDATA%\friday`); **Settings → Privacy → Remove my FRIDAY data…** lists the two folders (file counts and sizes only) and deletes them after you type `yes` (`FRIDAY_FEATURES_OFF=data-removal` hides it).

On Windows, **Settings…** in the tray menu opens a normal window for all of this: start at
sign-in, starting with administrator rights (so FRIDAY can control apps that run as
administrator; Windows asks once), naming the app, reading a window's text, the AI provider
and accounts, desktop control, coding agents, and the keys FRIDAY answers to.

Setup asks what FRIDAY may do (FRIDAY OS: the "What may FRIDAY do?" step; Windows:
the installer's Customize page and the tray menu): control windows, apps, volume
and music; run scheduled tasks; name the app a selection came from; send a
window's text instead of a screenshot. All are on by default, and each
can be changed later (`FRIDAY_DESKTOP=0`, `FRIDAY_STANDING_TASKS=0`,
`friday app-context off`, `friday screen-text off` or the Windows tray menu).

API keys you add are kept out of the plain settings file where the system has a keychain. On Windows
they go to Credential Manager (a key already in `friday.env` moves there when the tray starts; the file
keeps `NAME=keyring:` in its place). On Linux, `friday secrets keychain` moves them to your desktop
keyring (GNOME Keyring or KWallet, through `secret-tool`) and `friday secrets file` moves them back; a
keyring that is still locked when FRIDAY starts leaves those providers out until you unlock it and
restart FRIDAY (`systemctl --user restart friday-linux-daemon`).

## Security

FRIDAY runs on a real desktop with real consequences. Safety is a first-class
design constraint, not an afterthought.

### Permission layer

Every action that touches the outside world flows through a permission gate
before execution. **Implementation:** `PermissionEngine` inside the AgentKernel
(`services/action-runtime`, `friday-actions`) is the sole authority —
adapters never decide their own permissions. Decisions include `AllowOnce` /
`AllowAlways` / `Deny` / `Sandbox`, plus a static always-deny list aligned with
the forbidden actions below. Every dispatch also records an `AuditEntry`
(who / what / when / trace / latency / result).

The gate consults:

1. A static policy of **forbidden** actions (never allowed).
2. A per-session **allow-list** the user has approved.
3. An **explicit approval** prompt for anything not already allowed.

Dangerous operations **never** execute silently.

### Forbidden by default

FRIDAY must NEVER do any of the following without explicit, per-action approval:

- Delete user files or directories.
- Format drives or partitions.
- Send emails or messages on the user's behalf.
- Transfer money or make purchases.
- Install or uninstall software.
- Modify system/security settings.
- Exfiltrate data outside the local machine.

### Secrets

- No secrets are ever committed to the repository.
- Credentials live in OS-backed secure storage or a local `.env` (git-ignored).
- API keys are passed to plugins via `PluginContext.config`, never logged.
- The logger redacts known secret fields.

### Sandboxing

- Plugins run with least privilege.
- Native integrations (C#, terminal) execute in constrained contexts where
  possible.
- Every privileged action writes an immutable audit entry (who, what, when,
  trace id).

### Auditability

The "log everything" rule (`telemetry.rs`) captures voice, planning, errors,
actions, memory, latency, models, and performance. Combined with `trace_id`,
any autonomous decision can be replayed and explained after the fact.

### Supply chain

- Target: plugins are signed; unsigned plugins rejected in release builds
  (enforcement lands with packaging / installer).
- Dependencies are pinned (`Cargo.lock`) and audited in CI as the pipeline
  hardens.

### Status

| Control | State |
| ------- | ----- |
| PermissionEngine + always-deny list | ✅ In AgentKernel |
| Audit trail (in-memory ring) | ✅ |
| Secrets not committed | ✅ Policy |
| Plugin signing / constrained sandbox | ⏳ Packaging / hardening |
