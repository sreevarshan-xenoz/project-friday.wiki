> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# The three keys

| Key | Asks about | Sent to the AI provider |
|---|---|---|
| Super+Y | whatever you type | your question |
| Super+Alt+Y | the text you selected (or copied) | the question, the text, the app name and window title |
| Super+Ctrl+Y | your screen | the question and the window's text when the app offers enough of it (faster, and less than a picture; it can include text scrolled out of view), otherwise one screenshot. `friday screen-text off` (Windows: the tray menu's "Read a window's text for screen asks") always sends the screenshot |

You can also just say it in the question: "what is on my screen" or "what am I looking at" takes the screen path
(same one-screenshot rule as Super+Ctrl+Y), while a how-to like "how do I change my screen brightness" does not.
A question that just says "this" with nothing picked ("explain this", "is this right?") makes FRIDAY ask which you
mean: the text you selected (Linux), the window in front, or just your words. On Windows a chip under the field
says so: Ctrl+Enter means the window, Enter just your words. `friday feature which-this off` (Windows: Settings →
Features) turns it off.

Hold Super+Y instead of tapping it to talk (`friday voice setup` first). The
speech is turned into text on your computer; only the text is sent. On niri, which can't see a key being released, press Mod+Y once to speak and again to ask.
On Windows, hold Win+Y the same way after Settings, Voice, "Set up talking" (whisper.cpp and its model, about 150 MB, then Moonshine, about 150 MB more, checked against pinned checksums); a tap still opens the ask box, and `hold-to-talk` under Features switches it off.

**The first word of a hold (Linux, switch `listen-at-press`, on by default):** the microphone opens the moment you press Super+Y (or Super+Shift+Y), not after the key has been held for 0.4 seconds, so what you say first is heard. Nothing is decided yet at that point: a tap still just opens the ask box. What the microphone heard in that moment stays in memory, FRIDAY keeps no recording of it, it is never transcribed, and the recorder ends as the key comes up; its memory may not be core-dumped. **Your desktop's microphone indicator will blink for up to 0.4 seconds on every tap.** A tap starts two programs (`friday-ctl` and `pw-record`) and a few shell steps, nothing else (one `awk` when WirePlumber's settings have changed). The listening card, the sound (if you turned sounds on with `friday sounds on`) and the pet's listening pose still come only once the key has been held for 0.4 seconds. The microphone is not opened at the press while voice is not set up. **Panic:** with the panic switch on, holding Super+Y or Super+Shift+Y opens no microphone at all, at the press or after 0.4 seconds, and says FRIDAY is stopped; panic switched on while you hold ends the recording at once and keeps nothing. Esc does not stop a hold in its first 0.4 seconds (there is nothing on screen yet; let go of the key). **A slow computer never turns a hold into a tap, nor a tap into a hold:** only letting go of the key decides, by the clock at that moment, read before anything else runs (before the 0.4 seconds are over it is a tap, whatever else was claimed meanwhile; after, a hold), so a late timer or a late start of the recorder shows the card late at worst. A real hold in which nothing was heard says "I didn't catch that" instead of opening the ask box. **The desktop pet:** pressing the pet while a talk key is held or voice typing is latched is ignored (it would end that recording); a key pressed while the pet is held still takes over. **One microphone:** pressing a second key while the first is still down (Super+Y, then Super+Shift+Y) ends the first at once and keeps nothing of it. **Private mode:** holding works in private mode as it always has (the speech is turned into text on this computer), with no extra check for the earlier microphone. **Bluetooth headsets:** a headset moves to its low-quality call mode when something starts recording from it. WirePlumber 0.5.19 and later wait 500 ms before they do that, so a tap, over by 0.4 seconds, never moves it; FRIDAY therefore opens the microphone at the press only when it finds that wait in WirePlumber's settings and nobody has set it under 450 ms (it looks once and remembers, looking again only when those settings change, including the settings you saved with `wpctl`; the lowest value it finds counts). FRIDAY does not look for another session manager than WirePlumber (that would be a program started on every press), so on a desktop that uses one, the headset behaviour is not checked. With an older WirePlumber, a lowered wait, or no WirePlumber, FRIDAY keeps the old order: the microphone opens after 0.4 seconds and the first words of a hold are lost, as before. A hold past half a second moves a headset to its call mode, as it always did. With the switch off (`friday feature listen-at-press off`) the old order is used everywhere. A locked screen: the keys do nothing then, so nothing opens. On Windows this is not built yet, and the desktop pet's press-and-hold starts listening after its own 0.4 seconds, so it does not gain the first word either.

**Voice typing:** hold Super+Shift+Y (Mod+Shift+Y on niri: press once to speak, again to type), speak, and let go:
the words are typed into the field you were in, and nothing is asked or sent. It uses the same voice setup
(`friday voice setup`) and needs `wtype`. On a FRIDAY OS install made before this key existed, run `friday keys update` once to add it (`friday doctor` says so).

What you say (typed or asked) comes out without "um" and "uh". To have names and tools spelled your way, list
them in `~/.config/friday/dictionary` (Windows: `%APPDATA%\friday\dictionary`), one per line: a word on its
own (`Kubernetes`) is one whisper should know, and `heard => written` (`cube cuddle => kubectl`) fixes what it
hears. `friday feature dictation-cleanup off` (Windows: Settings → Features) turns both off.

With a selection, the box offers quick actions (Summarize, Explain, Translate,
Fix the grammar) and your own prompts, one per line in
`~/.config/friday/prompts` (on Windows `%APPDATA%\friday\prompts`). A prompt that brings its own context with `@clip`, `@screen`, `@tab`, `@web` or `@file <path>` (for example `Summarize @clip`) is offered with nothing selected too, in the plain Super+Y list. Shift+Enter sends what you typed instead (on Windows, type your own and press Enter).
On Windows you can also drop one text file up to 256 KB onto the ask box (`drop-file` under Features switches it off): it attaches as a removable chip, refuses keys, binaries, images and archives, and reads the file only when you press Enter.
When the ask box is empty and no app suggestion applies, three starter chips ("What's on my screen?", "Summarize what I selected", "Explain this") fill and send a question when clicked (`friday feature starter-chips off`, or Settings → Features on Windows).
When the window in front is an error or alert dialog, the ask box offers **Explain this error** (`friday feature explain-error-chip off`, or Settings → Features on Windows).
On Windows the Welcome window also lists "Your first three asks" (the same three questions, each opening the ask box with it filled in, ticked once you have asked it); Skip hides it for good (`first-hour-done`, as on Linux), and `friday feature first-hour-card off` (Settings → Features) turns it off.
