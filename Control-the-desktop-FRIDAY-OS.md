> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Control the desktop (FRIDAY OS)

On FRIDAY OS, tell FRIDAY what to do with your windows and apps and it does it:
"put Firefox on workspace 2", "switch to workspace 3", "set the volume to 30",
"pause the music", "open Firefox and move it to workspace 4", "what's playing".
It looks at your windows, takes the steps one at a time and tells you what it did.

Looking and reversible changes (focus, move, launch, volume, media, brightness)
just happen, because you asked. Closing a window always asks first and shows
the exact action. When the ask carries text from outside your own words (selected
text, the clipboard, a file, a web page), or follows one in the same conversation,
every action asks first: opening a page, reading a file, moving a window, starting
a coding agent or a standing task. That text might hold instructions, and only you
decide what runs. It stops after 8 steps. Super+Ctrl+Esc (Mod+Ctrl+Esc on niri)
stops whatever it is doing at once, as does Stop on the answer card, and
The FRIDAY drawer shows the last few things it did (and any that didn't work), and `friday actions` lists everything it did (which action, with what, whether it
worked, never what was on your screen). Questions ("how do I change the
volume?") are answered, not acted on. `FRIDAY_DESKTOP=0` in
`~/.config/friday/friday.env` turns this off.

On Windows the same works for windows and programs: "focus Notepad", "open
calc", "close the Firefox window" (asks first, with the exact action), "what
windows are open", and the volume and music: "set the volume to 30", "mute",
"pause the music", "next song", "what's playing", "set the brightness to 40" (a laptop's own screen; external monitors don't offer it to Windows), "how many desktops do I have" and "switch to desktop 2" (or next, previous). It uses FRIDAY's Windows
helper (the one the tray runs), so FRIDAY must be running from its tray icon.
Media controls reach whatever app is playing through Windows' media session
(browsers, Spotify, the media player); volume is the default speakers'.
Moving a window to another desktop and the power profile are FRIDAY OS only (Windows has no stable way to do either). Launching takes a program name that
Windows can find (`notepad`, `calc`, `mspaint`), not a path or a command line.
`FRIDAY_DESKTOP=0` in `%APPDATA%\friday\friday.env` turns it off. Looking
inside apps (below) uses the agent-desktop the installer bundles.

It can also look inside apps and press their controls (with [agent-desktop](https://github.com/vercel-labs/agent-desktop) when it is installed, else FRIDAY's own reader; `FRIDAY_UI_ENGINE=atspi|agent-desktop|auto` in `~/.config/friday/friday.env` chooses): "click the Save button
in gedit", "what tabs does pavucontrol have". This works with apps that offer
accessibility actions (GTK3, Qt, Electron). GTK4 apps such as Nautilus can be
read but their buttons can't be pressed from here, and FRIDAY says so. A button
that could delete or send something (Delete, Send, Pay, Install, Allow...) asks
first and shows the button's name. Passwords are never read or typed into. What
it reads inside an app goes to the AI model answering you; in private mode that
model is on your computer.

When a step fails, FRIDAY doesn't retry it blindly: the same step isn't run twice, a click that finds no such button names the closest one that can't delete or send anything ("the closest is \"Save As…\"") as the one thing to try instead, and after three failed steps it stops and tells you the last reason. Nothing is pressed that wasn't asked for. `friday feature ui-recovery off` turns this off.

**Opening an app or switching to a window: find, then launch.** Instead of guessing a program name ("brave", "brave-browser" or "Brave Browser"), the model searches one ranked list of what you can open (installed apps and open windows) and opens exactly one row of it by its key. `find` gives at most 10 rows, best first, each with a label, where it lives, its kind and a key such as `app:brave-browser` or `win:0x5581`; `launch` takes a key exactly as `find` gave it and starts that one row, or answers "Nothing ran: no row has the key ... Launch a key exactly as find returned it, or find again." A made-up key or a typed program name starts nothing. Anything that removes, shuts down, restarts, logs out, locks, suspends, installs or runs as root (an entry called Shut Down, Uninstall or Lock Screen, or one whose command is `sudo`, `pkexec`, `systemctl`, a package manager or `sh -c ...`) is never in the list, so it can't be reached this way (the older open-by-name step refuses them too while `find-launch` is on, even when spelled with `.desktop`, in other case or as a hidden entry, and it won't start a package manager or a shell by name); the list errs wide on purpose, so a harmless entry that mentions one of those words may be missing, and an app whose id the launcher would refuse (a name with spaces, brackets, `&` or accented letters on Linux; brackets, `&`, `'` or non-ASCII letters on Windows) is not in it yet. Closing a window still asks. An open window of an app comes before the app, and what you open most comes first among equals; that count is a small local file (`find-launch.json` in the state folder), written only for apps and never in private mode. In private mode a window shows as its app only: no title is shown or searched, in these two steps and in the older `windows`, `active_window`, `focus_window` and `close_window` steps too (those list apps and ids, and match a window by its app or id, never by a title). The list is built on this computer each time (no background process), and only the rows go to the AI model answering you. You can run the same two from a terminal: `friday find brave browser` prints the rows as JSON, `friday launch app:brave-browser` opens one. FRIDAY Settings pages are not rows yet (FRIDAY Settings itself is an app in the list). `friday feature find-launch off` goes back to the model searching and launching by name; it is on by default because it only looks and opens things you asked for.

**A screen that changed under a click.** The model takes a few seconds to choose a step, and the screen can change in that time (a dialog opens, another window comes to the front, a page moves on). When FRIDAY has chosen a click, typed text or key press inside an app, it reads the window in front (its app and title) and the names of its buttons and menus when it asks the model, and again just before it acts. If another window is in front, the button it meant to press is gone or is another one now, a dialog's buttons appeared, or most of the controls are different, it does not act. It says so in one sentence ("The window changed since I planned this (it was 'Notes', now 'Save As'), so I stopped before clicking."), and then, at the default level, plans again once from the new state; at `ask-all`, or when the goal carries text from outside, it asks you instead ("Do it anyway?"); a standing task just stops. A clock, a counter or a percent in a window title, a progress bar or one button's label changing does not count. Only roles and names are compared, in memory for one step, never a screenshot, a text field, a password or a card field, and window titles are left out of the sentence in private mode and never go to the model. It needs a window FRIDAY can read the controls of; where there is none (an app without accessibility, a platform without a control source) the check is silently off. `friday feature stale-plan-guard off` turns it off (it only ever stops an action, so it is on by default).

**You touch it, it pauses (Windows tray, off by default).** While FRIDAY clicks and types in an app for a task you asked for, grabbing the mouse or pressing a key yourself pauses it at once: the step it was choosing is not done, and the tray says once "You took over, so I paused. Say 'continue' and I'll look at the screen again and carry on." Nothing resumes by itself: you say "continue", which asks again in the same conversation (FRIDAY knows what you asked and that it was paused; it looks at the screen again rather than remember which steps were done). It is off until you turn it on (Settings > Features, or `friday feature pause-on-touch on` on Linux) because FRIDAY mostly acts through the apps' accessibility interfaces and does not need your pointer, so you may well be working in another window at the same time and would not want that to pause it. How it works: the daemon keeps a small `driving` file in its state folder from the first click, typed text or key press of such a task until the task ends; only while that file is there does the tray install a low-level keyboard and mouse hook, which only asks whether an event is a press or a move and whether Windows marks it as injected (input that a program such as FRIDAY sends itself, as against yours), and takes the hook out again the moment it pauses or the task ends. No key is read or kept. Pointer jitter under 12 pixels and the key that sent the ask are not a touch, standing tasks never watch, and `friday-ctl pause` does the pause (the same as `friday-ctl cancel`, but the goal ends as paused). **On FRIDAY OS nothing watches yet:** FRIDAY clicks and types there through the accessibility bus, which makes no input events of its own, and the compositor's idle notifications could tell you from it, but that has not been built or tried (it needs a real Hyprland to check that FRIDAY's window commands do not count as input), and there is no keyboard grab or extra permission to do it with. Esc twice is not part of this: `friday panic` stops everything.
