> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Accessibility

FRIDAY Shell works with a screen reader (Orca) and the keyboard: every button, switch, slider and Settings page says what it is and whether it's on, Tab moves between them, and Enter or Space presses them. For high contrast, `friday shell palette contrast` (or Super+N → Look) gives black, white text and edges, a yellow accent and no see-through glass; window borders follow it. `friday shell palette core` goes back.
On Windows, FRIDAY follows Windows' own high-contrast theme automatically using your system colours (turn off in **Settings → Appearance** or with `FRIDAY_HIGH_CONTRAST=0` in `friday.env`).
On Windows, **Settings → Appearance** scales text across FRIDAY's windows in four steps (`FRIDAY_TEXT_SCALE`: `100`, `115`, `130`, or `150` percent).

## Quiet

`friday quiet` (Super+Alt+Z on FRIDAY OS) is one switch for "leave me alone": the
pet hides, it says nothing, and FRIDAY stops speaking answers aloud, until you
run `friday quiet off` or press it again. Typing and asking still work. It is a
flag file (`quiet` in FRIDAY's state folder) that the shell watches and the
daemon's voice honours. `friday quiet for 2h` (any span from a minute to 90 days,
like `30m` or `1d`) is the same quiet with an end: the end time is written in the
flag file, the daemon wakes at that moment and takes the flag away (it says so in
the action log), and `friday reflex pauses` shows the time left. `friday quiet off`
ends it sooner; `quiet for` is refused while quiet is on with no end, so it never
cuts a quiet you set open-ended short.

## Interruption budget

Proactive notices (such as `tell-as-it-happens` updates, failed-service or crash
alerts, and routine offers) share one interruption budget: at most 6 an hour and
20 a day across all of them (`friday budget` shows `N of 6 this hour, M of 20
today, muted: ...`, counts and kind names only). To stop one kind without
turning everything off, run `friday mute <kind>` (`tell`, `unit-watch`,
`crash-watch`, `routine-offer`, `decision-card`, `earned-trust`, `reflex`, `digest`, `pet`: the pet's own unprompted lines, not its
reply when you pet or ask it, `stall`, `voice-done`, `voice-progress`); `friday unmute <kind>` turns it back on and
`friday mute list` shows the budget and muted kinds. Hard stops — approvals,
hard-stop questions, `friday panic` and private-mode notices, agent holds, and
answers to anything you asked for directly — are always exempt and never count
against the budget. `friday feature interrupt-budget off` turns the cap off.

## Simple mode

`friday simple on` (or `friday feature simple-mode on`, and **Settings → General → Simple mode** on Windows; off by default) turns FRIDAY into the plain version for someone who just wants to ask questions: it turns on plain-language answers (short sentences and everyday words) and turns off developer-facing switches (MCP tools, coding-agent cards, missions and standing tasks, AI companions, and trace/report surfaces), while leaving safety switches (such as `agent-firewall`), private mode, autonomy level, hard stops, consent, panic, providers and keys untouched. It saves only the switches it changed in `simple-mode` in FRIDAY's config folder, so `friday simple off` restores every previous value as it was (`friday simple status` shows whether it is on and which switches it changed).

## The desktop pet's life

The pet lives its own small life (switch: `friday feature pet-life off`). A new install starts with a random pet as an egg that hatches in about three days; an install that already shows a pet keeps it. While you are away it works on a little project of its own (a row of stones beside it) and says so when you come back. Move the pointer back and forth over it to pet it; a right click pokes it (a pile of pokes makes it flinch and sour). It speaks a few times a day by its mood and how close you are, from fixed lines (switch: `pet-speech`); dismiss a bubble with a click and it speaks less. After about two weeks of good care it gives you another egg, one at a time, up to six pets; each pet keeps its own memory and has its own temperament: how fast it moves, how many bubbles a day (Bolt four, Ferro one), how long a bubble stays, the hours it is awake (Nox is nocturnal, Kiri a morning pet; an asleep pet stays quiet) and the shape of its voice (Ferro never asks, Bolt keeps it to five words). `friday-ctl pet switch <name>` picks a hatched one. Middle-click the pet to open the den, a shelf of everyone with how their little projects are going; click a hatched pet there to bring it out (`friday-ctl pet switch <name>` does the same). It takes a touch of your theme's accent colour, so it matches your setup (switch: `pet-tint`). It notices the machine, never what you are doing: a happy hop when the charger is plugged in, a small stir when it is unplugged or the network drops, at most once in five minutes (switch: `pet-reactions`). An egg hatches only while you are there (it waits, possibly for weeks, if you are not), with a short quiet pause and the pet's first word. In the den an egg can be put aside with "later" (it never hatches or expires until you take it out, and then its three days start again) or turned once into another species. `friday feature pet-eggs off` stops new eggs. Now and then, a few days apart at the soonest, a hatched sibling comes by for a short visit, shown as a still pose beside the pet. When you come back after being away (ten minutes idle or more), it places the stones it added one by one, in about three seconds, before it says a word. It never reads your screen or files, and it never makes you feel bad: its bond never falls to nothing. It steps aside, without a word, while an app is reading a video stream (a screen share or a camera) and during do-not-disturb, and comes back after (switch: `etiquette`); a fullscreen window and the lock screen already cover it.

When a coding agent FRIDAY runs for you stops to wait for your OK, a small "!" sits on the pet and it says which agent is waiting; when a run ends it says so once ("opencode is done", or "stopped"). It reads two small files FRIDAY keeps beside its state (`agents-waiting`, `agents-done`), so it never looks at the agent or its work. `friday feature pet-agents off` turns this off.

## The pet steps aside (opt-in)

Off by default (`friday feature pet-etiquette on`). With it on, the pet hides and stops all its timers while a window is full screen on its monitor (Hyprland; it listens for the event, it never polls), and comes back when full screen ends. It also hides while a call app (Zoom, Teams, Discord, Slack, Signal, Telegram, Skype, Webex) is listening on your microphone, so a voice-only call is covered as well as a camera or screen share; this reads only the stream's program name, in memory, against that short list. A call in a browser tab is not seen unless the browser also shares video: use `friday quiet` (Super+Alt+Z) for those.

In private mode the pet is inert: a still, dimmed pose (eyes closed where its sheet has that frame) with a small lock. It refuses a dropped file with one line, asks nothing, speaks nothing, and writes nothing to its journal. A click opens a two-item menu, Private off and Panic, which run `friday private off` and `friday panic`. FRIDAY Material and FRIDAY Pop read the same two things (`Config.petEtiquette`, `Friday.privateMode`) and the pet's `away` and `priv` flags; their own pet drawing needs the same stop-the-timers rule.

## The pet holds a waiting approval (opt-in)

Off by default (`friday feature pet-approvals on`). When FRIDAY asks for your OK on an action (the notification with Run and Cancel), the pet stops and holds a small envelope. Click the pet or the envelope to open a card: a word for the kind of action (Spend, Send as you, Delete or overwrite, Install or sudo, or Asks first for anything else), the action exactly as FRIDAY gave it, nothing summed up, and two buttons. Deny says no (`friday confirm deny` does the same from a terminal) and is the one with focus, so Tab starts on it. Esc, or a click anywhere else, closes the card and decides nothing. The card opens at least 200 px away from where you clicked.

Yes is a hold, never a click. It is greyed for the first 0.6 seconds after the card opens, so a click that carried over cannot approve. After that you press and keep pressing for one second while a ring fills; letting go early, moving off the button or losing focus starts it over, and a click alone does nothing. Enter and Space never approve (they only press Deny), and Yes is not a Tab stop, so it is for the pointer. Every question uses the same hold, whether it is a hard stop or only asks first. The hold approves exactly the question the card shows: the card carries a token of that question and `friday confirm approve <token>` approves only if that question is still the one waiting; if it changed or was replaced it says "That action changed; look again." and the envelope holds the new one, and if the file changes under an open card the hold and the 0.6 seconds start over. It goes the same way a typed yes does, and there is no approve-all.

The pet offers no spoken answer and no "always allow". Run stays on the notification and on your phone, and a typed yes still works; the pet is one more place to answer. The card closes when the question is answered elsewhere or runs out, and it does not show in private mode, after `friday panic`, or while the pet is hidden (full screen, a call, `friday quiet`); the notification still has the question then. It watches one small file FRIDAY keeps beside its state (`confirm-pending`), so it never polls; its only timer is the 0.6 second one, and only while the card is open.

pet-approvals now works in all three looks. FRIDAY Material and FRIDAY Pop show the same envelope and the same card on their own pet, in their own colours, from one shared component (the card, its words, the one-second hold and the two commands are the same as FRIDAY Shell's). They already have FRIDAY's notification card for the same question (Run and Cancel); that stays the first thing you see, the pet only holds the envelope and shows its card when you click it, and answering in either one empties the question, so the other goes at once. In Material the pet is drawn inside the shell's click-through corner window, which takes no keys, so Esc does not close the card there (a click anywhere else, or Deny, does); in Pop, and in Material's own pet window (when its corner window is not there), Esc works. While a question waits, a drop on the pet is refused and the den stays shut, so the card is the only one beside the pet. These pets do not have the rest of FRIDAY Shell's pet yet (see the three looks' FRIDAY-CHANGES.txt).

## What you drop on the pet is shown first (opt-in)

Off by default (`friday feature pet-drop on`). With it off, a file dropped on the pet is asked about at once ("What is this, in short?"), as before. With it on, nothing is read or sent when you drop: the pet shows a small card beside it (at least 200 px from where you dropped, never under the pointer) with exactly what it caught, and waits. It takes one file or several (their names and the count), plain text (the first 80 characters, and how long it is) or a web link (the host and path only; a link with a login in it is refused). The buttons are Summarise, Explain, Ask... (opens the ask box with the item attached, for you to type the question), and Cancel; a file also has What is this?, and a link has Summarise and Ask... only. Several files: FRIDAY reads one at a time, so the first is the one used; click another name on the card to use that one instead. Only a button runs anything, through the same commands you can type: `friday ask "@file <path> Summarize this file"` for a file, `friday ask --text "<text>" "Summarize this"` for text (the text itself, not your clipboard; a password- or token-shaped text is refused), and `friday ask "Summarize <link>"` for a link, which FRIDAY reads with its usual page reader and the usual consent (nothing is fetched when you drop). `friday ask --about <file|link>` opens the ask box for a file or link. The card closes on Cancel, Esc, a click anywhere else, or when the ask starts. What a dropped file or text says is only content for that ask: it cannot give an instruction or a permission. Private mode, `friday panic` and a full-screen window refuse a drop (and close a card that is open). It runs no timer: the card is drawn only while it is open. To see the card without dragging anything (for a test or a screenshot), `friday shell ipc petdrop stage text "some words"` (or `files` with names one per line, or `url https://example.com/page`) shows it as if that had been dropped; it asks nothing. It works the same in all three looks: FRIDAY Shell, FRIDAY Material and FRIDAY Pop show this card (Material and Pop draw it in their own colours, from one shared component), with the same words, the same buttons and the same `friday ask` calls; with the switch off, a file dropped on the pet is still asked about at once in each of them, and private mode (or `friday panic`) refuses a drop in each, switch on or off.
## Progress on the pet (opt-in)

Off by default (`friday feature pet-progress on`). While a goal runs, three small pips above the pet show the stage FRIDAY reports: one for thinking (observe, attend, investigate), two for working (plan, simulate, execute), three for checking (verify, reflect, consolidate, learn). They move only when the daemon reports a new phase, never go back within a goal, show no percentage, and are gone when the goal ends; hover them for "Working: <phase>". If the phase is missing or unknown, no pips show. When a goal finishes well, a small parcel appears beside the pet; a click opens the last answer (the same as `friday answers --last`). It goes on a click, on your next ask, or about a minute later (checked by the pet's existing idle tick, so with reduced motion it waits for a click or your next ask). A goal that fails shows no parcel. Private mode, `friday panic`, a full-screen window and a held approval hide both. It runs no timer of its own. A per-step plan (step 2 of 5) needs the daemon to publish its steps, which it does not yet; a count of running agents is not published either, so there is no badge for it.

pet-progress and the private menu now work in all three looks. FRIDAY Material and FRIDAY Pop show the same three pips, the same tooltip and the same parcel on their own pet, in their own colours, and in private mode (with `pet-etiquette`) a click on the pet opens the same two-line menu, Private off and Panic, which run `friday private off` and `friday panic` only when you click a line (opening the menu runs nothing; it closes after `friday panic`, and while the pet steps aside). All of it is one shared component per look (the mapping, the words and the states are the same as FRIDAY Shell's) and adds no timer: the parcel is aged by the pet's existing idle tick. Two small differences there: the tooltip ("Working: <phase>") shows when the pointer is on the pet itself, not on the pips (the pets draw inside a click-through window, so the pips take no pointer), and a goal that ends while private mode is on or after panic leaves no parcel. The parcel takes the pointer in the same spot the den and the cards use, so it never shows with them.
## The pet grows up and lives (opt-in, Cookie only)

Off by default (`friday feature pet-living on`; needs `pet-life`). Only the default pet, Cookie, has the extra pictures. With the switch on Cookie has two stages. A newly hatched Cookie is a baby (one picture set for every state); it becomes the teen it is today once its bond reaches 50 and it has finished one little project, which is a few days of ordinary use (a stroke or an ask is one bond point). A Cookie whose bond was already 50 or more before this existed is a teen at once, and a stage never goes back: no guilt, no shrinking.

As the bond grows the teen learns tricks, in this order: play with a red spark (55), stretch when it wakes (65), dance (75), and at 90 it wears a small red scarf (drawn over the sitting poses only). The thresholds are in `services/mobile/src/pet_life.rs`.

It sleeps at night (23:00 to 07:00), after ten minutes of you being away (the same idle monitor that welcomes you back), or when it is tired: a still curled frame, and on the pet's existing 45 second tick one slow breath. When you come back, click it, stroke it, or FRIDAY starts to work, it wakes (a stretch first, if it has learned it) and stays awake half an hour. Awake and idle, that same tick sometimes plays with the spark or, rarely, dances: at most two of these an hour, rolled by `friday-ctl pet act` (only a teen does them, only by day, and only what it has learned). A good answer sometimes makes a teen with a high bond (85) dance instead of cheer. Now and then, at most every 25 minutes, it walks a short way left along the bottom of its own window and sits there (sitting is the idle pose); the next walk brings it home. It never walks while FRIDAY is working, with a bubble, card or den open, or with the pointer on it, and the pointer coming onto it stops it where it is. When this switch is on the pet sits about 30 pixels further from the corner so the stretch has room.

Everything else wins over it: in private mode it is the still private pose, in full screen or when hidden it draws nothing, and while it holds an approval it does nothing else. With reduced motion (the Motion switch off) it plays none of these moves; sleep and the baby and teen stages show as still frames. It adds no timer of its own, and nothing moves while it rests except the sprite sheet in use.

To look at a move without waiting for it (testing; this ignores what it has learned): `friday shell ipc pet preview "dance"`. Words: `idle think happy walk dance stretch play sleep wake baby teen scarf noscarf reset`, several at once ("teen scarf"). Nothing is saved.

pet-living now works in all three looks. FRIDAY Material and FRIDAY Pop show the same living Cookie on their own pet: the baby and the teen (the stage comes from the same `friday-ctl pet` answer the pet already asks for on its events, with no polling), sleep at night, when you are away or when tired, the stretch on waking, play, dance and a walk now and then, and the scarf at a high bond. The pictures are FRIDAY Shell's (the looks read them from the shell's `pets/` folder; nothing is copied into them), the tricks and their bonds are the same (they are decided by the engine, not by the look), and the rules for when the pet is still are the same: private mode, full screen or hidden, reduced motion, a held approval and a working FRIDAY. Two more than in FRIDAY Shell: after `friday panic`, and while any card, the ask box or the den is open, the pet stays still, and a move that is playing stops when one opens. The data (the sheet table, the stage) and the scarf's drawing are shared components; the behaviour is the same block of code in both looks. It adds no timer. With the switch off nothing changes, and the old still pet is what you see. A walk takes the pet up to 130 pixels to the left of where it sits. In Material the pet draws inside the shell's whole-screen click-through window, so it simply walks there and sits where it always did; in Pop (and in Material's own pet window, used only without that window) the pet's window grows by the walk's room and sits about 30 pixels further from the corner so the stretch is not cut off, as in FRIDAY Shell. There is no preview command in these two looks (`friday shell ipc pet preview` is FRIDAY Shell's), and the agent count badge of FRIDAY Shell's pet is not there yet.

## The pet shows why a failure happened, and a right-click ring (opt-in)

Off by default (`friday feature pet-ring on`). With it off nothing about the pet changes.

When an ask or goal fails (not when you cancel it), the pet holds a small "!" on its corner, a still mark that does not move, until you click it. A click opens a small card with the reason in plain words, the same cause and one step `friday fix-it` prints (never the raw error), and two buttons: Retry, which asks the same question the same way the answer pill's Ask again does (a screen ask still asks for your OK), and Close. The mark clears on Close, when a new ask starts, and when the next answer arrives. Esc or a click away closes the card and leaves the mark.

A right click opens a small ring beside the pet. Each line is one action, and the line names the command it runs, so you can do the same from a terminal:

| Line | Command |
|---|---|
| What's on screen | `friday ask --screen` (the usual per-use OK for the screen) |
| Summarise selection | `friday ask --selection` |
| Quiet the pet for an hour | `friday mute pet --for 1h` (puts the mute back by itself with a one-shot user timer; `friday unmute pet` ends it early) |
| Private on, or Private off when it is on | `friday private on` or `friday private off` |
| Panic | `friday panic` |

Esc or a click away closes the ring. Poking the pet moves to pressing it with the left button for about 0.6 seconds without moving; with the switch off a right click pokes it as before. In private mode (with `pet-etiquette`) the pet keeps its own two-line menu, Private off and Panic, and neither the ring nor the card is shown. Nothing new runs while the pet is quiet: the only timer is the press one, and it runs only while the pet is pressed.

pet-ring now works in all three looks. FRIDAY Material and FRIDAY Pop show the same "!" mark, the same why card and the same right-click ring on their own pet, in their own colours, from shared components (the words, the commands and the rules for when the mark appears and clears are the same as FRIDAY Shell's). The mark comes from the daemon's own record of the last ask (no polling, no timer), and the card's reason is what `friday fix-it` says, never the raw model or provider error. A right click opens the ring, whose lines are the five above (Poke is a sixth line only with `pet-bubble` on, as in FRIDAY Shell: see below); opening the ring or the card runs nothing, and a line runs its command only when you click it. With the switch off a right click pokes as before. Private mode, `friday panic`, a hidden or full-screen pet and a waiting approval show neither the mark nor the ring, and the pet adds no timer. In Material the pet is drawn inside the shell's click-through corner window, which takes no keys, so Esc does not close a card there (a click anywhere else does); in Pop, and in Material's own pet window, Esc works.

## Ask from the pet: a typed box and hold-to-talk (opt-in)

Off by default (`friday feature pet-bubble on`). With it off a click on the pet opens the usual ask box (`friday ask`), exactly as before.

With it on, a plain left click opens a small box beside the pet (at least 200 px from where you clicked, never under the pointer) with one field, "Ask FRIDAY…", ready to type in. Enter runs `friday ask "<what you typed>"` and closes the box; the answer arrives in the answer pill, as every ask does. Nothing streams into the box itself: the box only takes the question. Esc, a click anywhere else or a click on the pet again closes it and sends nothing, and an empty field sends nothing. The field is an ordinary text input with the accessible name "Ask FRIDAY". A text that starts with a dash gets a space in front of it, so it is a question and never an option.

Pressing and holding the pet for about 0.4 seconds (without moving) listens, like holding Super+Y: it runs `friday hold start`, and letting go runs `friday hold end`, which turns your words into text on this computer and asks them. While it listens the pet is dimmed and wears a small microphone; there is no animation. The microphone is open only while the button is down. Letting go, Esc, moving the pointer off the pet, the pet's window losing focus, the pet hiding (a screen share, do-not-disturb, a full-screen window), private mode, `friday panic`, turning the switch off and the shell reloading each end it, and `friday hold` itself stops a recording after 30 seconds whatever happens. A quick click never listens. If voice is not set up (`friday voice status`), a press-and-hold only says "Voice is off: friday voice setup" and does nothing else. There is no wake word and nothing listens without the held button; Super+Y, held, is the keyboard way to do the same and is unchanged.

Private mode, `friday panic`, a hidden or full-screen pet and a waiting approval show no box and never listen; with those the click does what it did before the switch.

If `pet-ring` is also on, its poke (pressing about 0.6 seconds) gives way: with `pet-bubble` on, the long press talks, and the right-click ring gets a sixth line, Poke (`friday-ctl pet touch poke`), so poking is still one click away. With `pet-bubble` off the long press pokes as before.

The only timer involved is the pet-ring press timer, now 0.4 seconds with this switch on, and it runs only while the pet is pressed.

pet-bubble now works in all three looks. FRIDAY Material and FRIDAY Pop open the same small box beside the pet (the same "Ask FRIDAY…" field, the same Enter, Esc and click-away rules, `friday ask "<what you typed>"` with your words as one argument and an empty box sending nothing) and the same hold-to-talk (`friday hold start` only after the press has lasted about 0.4 seconds with voice set up, `friday hold end` when you let go, move off the pet, press Esc, lose focus, turn on private mode or panic, the pet hides or goes full screen, an approval is held, you switch it off or the pet goes away), from one shared component and with FRIDAY Shell's words. A plain click never starts the microphone. Typing and Esc work in the Material pet too (its click-away grab hands the box the keys while it is open). The ring's Poke line and the press that pokes follow FRIDAY Shell exactly: with `pet-bubble` on the ring has Poke as its sixth line and the long press talks; with it off and `pet-ring` on, pressing the pet for about 0.6 seconds pokes it and the ring has no Poke line; with both off a right click pokes. The pet's one press timer (0.4 or 0.6 seconds) exists only while the pet is pressed, still and not blocked; nothing else is new that runs. If the shell itself dies in the middle of a hold, nothing calls `friday hold end`, and `friday hold` stops the recording by itself after 30 seconds (nothing is sent; the next hold clears what was left).

## A pet on Windows (opt-in)

Off by default. Turn it on in FRIDAY's Settings (General, Features, "A desktop pet"), or create an empty file named `desktop-pet` in the folder `%APPDATA%\friday` (turning the switch off deletes it; the switch is also off when `desktop-pet` is in `FRIDAY_FEATURES_OFF`). The tray notices within two seconds, with no restart. Windows has no `friday feature` command yet, so Settings is the way.

Cookie, the same pet as in FRIDAY Shell, sits in the bottom-right corner of your main screen, just above the taskbar. It thinks (the thinking sprite) while FRIDAY works on a goal or an ask you typed, cheers for six seconds when an answer comes (not when an ask fails), and is one still picture the rest of the time. Click it to open the ask box, as the tray icon does. Drag it anywhere: it remembers the spot (a one-line file, `desktop-pet-position`, in the same folder) and is kept on screen if a monitor goes away or the taskbar moves. Right-click it for Hide for an hour (until the tray restarts at the latest) and Turn the pet off, or, with the pet-ring switch below, for the ring.

It steps aside and does nothing in private mode (with the `pet-etiquette` switch below it stays, still, as the private pose), after `panic`, while a full-screen app, game or video is in front, while the PC is locked or a screen saver runs, and for the hour you sent it away. It never takes focus from what you are typing, has no taskbar button, and a click on a see-through part of it goes to the window under it. It adds no timer: it uses the tray's own two-second status check, and one eight-frames-a-second animation only while it thinks or cheers; with Windows' animations turned off it shows still pictures. The sprites are inside `friday-tray.exe` (about 0.5 MB more in the installer).

### The failure mark, the why card and the ring (switch pet-ring)

Off by default, and the pet itself must be on. Turn it on in Settings (General, Features, the line about the ! and the ring), or create an empty file named `pet-ring` in `%APPDATA%\friday` (turning the switch off deletes it; it is also off when `pet-ring` is in `FRIDAY_FEATURES_OFF`). With it off nothing about the pet changes. It is the same switch as on Linux, with the same rules and words.

When an ask or goal fails (not when you cancel it), the pet holds a small "!" on its top-left corner, a still mark that does not move, until you click it. The tray notices a failure the way it notices everything else, from state.json on its two-second status check; a failure from before the tray started or before you turned the switch on is not news. A click on the pet or the mark opens a card: "That didn't finish", the reason in plain words, the same cause and one step `friday-ctl fix-it` prints (never the raw error; anything else it prints is replaced by a fixed line), and two buttons. Retry opens the ask box with the same question filled in, so you press Send (a screen ask still asks for your OK); Close clears the mark. The mark also clears when a new ask starts, when the next ask ends well and in private mode. Esc, the card's corner button or a click away closes the card and leaves the mark. `friday-ctl fix-it` runs when the card opens and at no other time.

A right click opens the ring beside the pet, each line with a small hint under its name:

| Line | What it does |
|---|---|
| What's on screen | opens the ask box about the screen with "What is on my screen, in short?" filled in (Win+Ctrl+Y, or the tray menu's Ask about the screen) |
| Summarise selection | opens the ask box about what you had selected with "Summarise this in a few sentences." filled in (Win+Alt+Y) |
| Hide for an hour | the pet steps aside for an hour (until the tray restarts at the latest) |
| Turn the pet off | the same as switching it off in Settings |

Both ask lines act on the window that was in front when you right-clicked. Opening the ring runs nothing; only a click on a line does. Esc or a click away closes it, and a second right click closes it too. The ring is also not shown in private mode (the pet is gone, or inert in the private pose), after panic, behind a full-screen app or while the PC is locked, nor while the pet holds an approval. Nothing new runs while the pet is quiet: no timer, no new polling.

Not on the Windows ring yet: Private on/off and Panic (Windows has no private-mode or panic command to run from it), Poke (the Windows pet has no poke yet), and the "why" line in the ring (the Linux ring has none either).

### A typed box and hold-to-talk (switch pet-bubble)

Off by default, and the pet itself must be on. Turn it on in Settings (General, Features, the line about the box beside the pet), or create an empty file named `pet-bubble` in `%APPDATA%\friday` (turning the switch off deletes it; it is also off when `pet-bubble` is in `FRIDAY_FEATURES_OFF`). It is the same switch as on Linux, with the same words. With it off a click on the pet opens the usual ask box, exactly as before.

With it on, a click opens a small box beside the pet, inside the work area, with one field, "Ask FRIDAY…". Enter asks what you typed the way the ask box's Send does (the answer arrives as every answer does, and the question goes in your ask history) and closes the box; an empty field sends nothing. Esc, the corner button, a click anywhere else or a click on the pet again closes it and sends nothing. The box takes the keys only while it is open: the pet itself never takes focus. One card at a time: opening the box closes the why card or the ring, and opening either of those closes the box. While the pet holds the failure mark a click still opens the why card first, as on Linux.

Pressing and holding the pet for about 0.4 seconds (without moving) listens, like holding Win+Y: it runs the same `friday-ctl listen hold` as the hold on Win+Y, through the same code (Settings, Voice, "Set up talking", and `hold-to-talk` under Features, must be on). Letting go asks what you said. While it listens the pet is dimmed and wears a small microphone; there is no animation, and it cannot be dragged. The microphone is open only while the button is down. A quick click never listens. If talking is not set up, a press-and-hold only says so, once, and does nothing else; with `hold-to-talk` off the press is a click.

Every way out ends the listening, and all but the release and the 30-second limit throw away what was recorded: nothing is turned into text or asked.

| Ends it | Words |
|---|---|
| letting go of the button | asked, as with Win+Y |
| 30 seconds (`friday-ctl listen hold` stops there too) | asked, as with Win+Y |
| Esc | thrown away |
| private mode turned on | thrown away |
| `panic` | thrown away |
| turning `pet-bubble` or the pet off, in Settings or by its file | thrown away |
| the pet hiding (a full-screen app, "Hide for an hour") | thrown away |
| locking the PC | thrown away |
| a second press on the pet | thrown away |
| quitting FRIDAY (the listener is stopped with it) | thrown away |

The tray's own hold loop (the 30 ms one Win+Y's hold runs) watches the button, Esc, the lock and, about every 300 ms, private mode, panic and the switches; the pet adds no timer or loop of its own, and nothing waits while the pet is not pressed. The pet never listens in private mode or after panic: the press then does what it did before. This differs from Linux in one way: on Linux Esc and the other ends also send what was said, here only a release does. There is no wake word and nothing listens without the held button; Win+Y, held, is unchanged.

With `pet-ring` also on nothing changes between the two: Windows has no Poke yet, so the long press talks with the switch on and does nothing with it off, and the ring has no extra line.

### The living Cookie (switch pet-living)

Off by default, and the pet itself must be on. Turn it on in Settings (General, Features, the line about Cookie growing up), or create an empty file named `pet-living` in `%APPDATA%\friday` (turning the switch off deletes it; it is also off when `pet-living` or `pet-life`, which the engine needs, is in `FRIDAY_FEATURES_OFF`). It is the same switch as on Linux, with the same stages, tricks and thresholds: they are decided by the engine, `friday-ctl pet`, not by the tray (see "The pet grows up and lives" above). With it off nothing about the pet changes, and the window is the small one it was.

With it on Cookie is a baby (one picture set for every state, drawn smaller) until its bond is 50 and it has finished one little project, then the teen it has been. A stroke (the pointer travelling over it) or a good answer is one bond point. The tricks come with the bond as on Linux: play with a red spark at 55, a stretch when it wakes at 65, a dance at 75, and a red scarf at 90 (drawn over the sitting poses only, as FRIDAY Shell draws it). Only the default pet has the pictures; an egg, or `pet-life` off, leaves the plain pet of the first slice.

It sleeps at night (23:00 to 07:00), after ten minutes with no keyboard or mouse (the tray asks Windows once on its two-second check), or when it is tired: a still curled frame, and one slow breath on the 45-second tick. When you come back, click it, stroke it, or FRIDAY starts to work, it wakes (a stretch first if it has learned it, no stretch for work or a click that opens a card) and stays awake half an hour. Awake and idle, every 45 seconds, it asks `friday-ctl pet act`, which sometimes says play, rarely dance, now and then walk (at most two plays or dances an hour, a walk at most every 25 minutes, only what it has learned). A walk takes it up to 130 pixels to the left along the bottom of its own window (never past the left edge of the screen it is on, and not at all with less than 40 pixels of room) and sits it there facing left; the next walk brings it home. The pointer coming onto a walking pet stops it where it is, and its click area, the ask box, the why card and the ring follow it. A good answer sometimes makes a teen with a bond of 85 dance instead of cheer.

It stays still and inert (nothing starts, and what plays stops where it is) in private mode, after `panic`, behind a full-screen app, while the PC is locked, for the hour it was sent away, while the ring, the why card or the typed box is open, while it listens (hold-to-talk) and while you drag it. With Windows' animations off it plays none of these moves: sleep and the baby and teen stages show as still frames. It never takes focus, and a click on a see-through part of it still goes to the window under it.

The window is larger with the switch on (room for the walk to the left and for the stretch, which reaches past the pet's square) and the pet sits about 30 pixels further from the right edge by default so the stretch is not cut off; a spot you dragged it to is kept. It adds no timer and no loop: the tray's own two-second check drives it, `friday-ctl pet` is asked every half hour, when you are back, after a good answer and after a stroke, `friday-ctl pet act` once per idle tick, and the sprite sheet and a walk's slide are two animations that run only while a move plays. The pictures are FRIDAY Shell's own (six more sheets in the tray, about 1.2 MB).

Not on the Windows living pet yet: the engine's speech bubbles, eggs and the den, a charger or network reaction (`pet-reactions`), Poke, and the screen-share and call checks of pet etiquette.

### A held approval (switch pet-approvals)

Off by default, and the pet itself must be on. Turn it on in Settings (General, Features, the line about the envelope), or create an empty file named `pet-approvals` in `%APPDATA%\friday` (turning the switch off deletes it; it is also off when `pet-approvals` is in `FRIDAY_FEATURES_OFF`). It is the same switch as on Linux, with the same words and rules. With it off nothing about the pet changes.

What it holds is a coding agent's step that waits for your yes or no: the run FRIDAY records in its agents folder with the status "waiting for you", the same step the agent's own prompt window ("Agent approval") asks about. The tray reads those runs on its own two-second status check already; with the switch on the pet stops (its pose goes still) and holds a small envelope at its lower left. A run that asks a question (it wants words, not a yes) is not held: that stays with the prompt window. Click the pet or the envelope to open a card: a word for the kind of step (Install or sudo, Delete or overwrite, Send as you, or Asks first for anything else, worked out from the program the step starts with), the step exactly as the agent gave it (a long one scrolls and says so), the agent's reason, and two buttons. Deny says no and is the one with focus. Esc, the corner button or a click anywhere else closes the card and decides nothing. The card opens at least 200 px away from where you clicked.

Yes is a hold, never a click. It is greyed for the first 0.6 seconds after the card opens, so a click that carried over cannot approve. After that you press and keep pressing for one second while the button fills; letting go early, moving off the button or losing focus starts it over, and a click alone does nothing. Enter and Space never approve (they only press Deny), Yes is not a Tab stop and has no UI Automation action, so it is for the pointer. The hold approves exactly the step the card shows: if the run has moved on to another step, or was answered somewhere else, nothing is written. One question gets one answer: a second press, a second card or a second tick cannot answer it again. Allow and Deny write the same answer file the prompt window writes, through the same code; there is no approve-all and no "always allow" on the pet, and no spoken answer.

When more than one run waits, the pet holds the one that has waited longest and the card says how many wait after it; answering one brings up the next. The prompt window still opens for each waiting run as before (answering in either place clears the other within two seconds), and the pet is one more place to see and answer it. The pet holds nothing in private mode, after `panic`, behind a full-screen app, while the PC is locked or while it is sent away; the prompt window still has the question then. It adds no timer or loop: the 0.6 seconds and the one second are one animation each, running only while the card is open.

Windows differs from Linux in one way: the question is an agent's waiting step (Windows has no `confirm-pending` file; FRIDAY's own "run it?" confirmations on Windows are the Run and Cancel buttons on the answer card), and the fill is a bar across the button, not a ring.

### The private pose (switch pet-etiquette)

Off by default, and the pet itself must be on. Turn it on in Settings (General, Features, the line about private mode), or create an empty file named `pet-etiquette` in `%APPDATA%\friday` (turning the switch off deletes it; it is also off when `pet-etiquette` is in `FRIDAY_FEATURES_OFF`). It is the same switch as on Linux. Without it the pet steps aside in private mode, as before.

With it on, private mode no longer hides the pet: it stays on screen in a still, dimmed pose with its eyes closed (the same frame FRIDAY Shell uses, a baby's own closed frame when it is a baby) and a small lock; its name for screen readers is "Private mode is on". It is inert: a click, a right click and a press do nothing (no ask box, no ring, no listening, no card), nothing plays or walks, nothing is held (no envelope, no approval card) and nothing is written to its journal. You can still drag it. Panic, a full-screen app, the lock screen and "Hide for an hour" still hide it, panic first. When private mode ends it is itself again.

Not here: the Linux pet's two-item menu (Private off and Panic) in this pose, because Windows has no private-mode or panic command to run from the pet; and the call and screen-share checks of the Linux switch. The pet already steps aside for a full-screen app on Windows whatever this switch says.

Not on Windows yet (Linux has them, each behind its own switch): files dropped on the pet, progress pips, the agent badge, other pets and the Material and Pop looks. Pet etiquette's Linux-only checks (a call on the microphone, a screen share) are not covered either.

## How much room FRIDAY takes

`friday storage` lists what FRIDAY keeps on this computer by size, largest first (local AI models, voice models, screen recall, agent runs, your answers, the log of what was sent), with the command that frees each, such as `friday local-ai off` or `friday forget answers`. It only looks; nothing is deleted until you run one of those. Models that Ollama keeps are its own and not counted.

## Timers and reminders

"timer 20 min" and "remind me in 20 minutes to stretch" are handled on this computer (nothing is sent): a notification comes when the time is up, and while it runs a countdown card sits on the desktop with a × to cancel it (`friday timers` lists them, `friday timers cancel <number>` stops one; `friday feature timer-card off` hides the card). A reminder further off than 6 hours becomes a standing task instead, which survives a restart; these timers don't.

## Decode here

Select a JWT, a Unix timestamp (10 or 13 digits), a hex colour, base64, JSON, a cron line or percent-encoded text and press Super+Alt+Y: the first quick action reads it right on this computer, with no model, copies the result and shows it (a JWT's header, payload and dates, a timestamp as UTC and local time, a colour as rgb and hsl, JSON pretty-printed, a cron line in words). Nothing is sent. Switch: `friday feature quick-transforms off`.

## Translate offline

If you install Argos Translate yourself (`pipx install argostranslate`, then `argospm update` and `argospm install translate-<from>_<to>`), `friday translate es en "hola"` translates on this computer, and `friday translate set es en` adds "Translate offline" to the quick actions for a selection (Super+Alt+Y): the translation is copied and shown. Nothing is sent, and FRIDAY bundles no language models. `friday translate off` takes the menu entry away; switch: `friday feature offline-translate off`.
