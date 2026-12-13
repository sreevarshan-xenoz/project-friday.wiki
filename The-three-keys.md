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
