> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# The answer pill

The answer opens in a pill under the bar and grows as it streams in. While FRIDAY listens, thinks or speaks,
the pill shows ribbons of light that flow like a voice (slow while listening, quick while thinking).

- **Copy**, or **Type it** into the window you were in (replacing the selection).
- **Follow up** asks about that answer; **Ask again** repeats the question the
  same way; **Try another model** asks a different model to answer with more care.
- **That was wrong** keeps a note of how it was asked and answered (no text) and offers **Try a better model** (`friday feature wrong-retry-button off` turns that follow-up button off).
- **Full answer** opens it in a terminal. Esc (after one click on the card: the pill never takes the keyboard from the app you are typing in, so Esc reaches it only once you have clicked it) or a quiet minute puts it away.
- In the aperture bar the top capsule also types the answer's first sentence in once, slanted, and fades it after a few seconds (never in private mode or for a private answer, secrets masked); click it for the full answer. `friday feature reply-line off` turns it off.

Questions asked within 15 minutes of each other are one conversation: FRIDAY
sees your last few questions and its answers, so "and the second one?" works,
even after FRIDAY restarts. After 15 quiet minutes the next question starts a
new one; `friday ask --new` starts one at once. `friday forget memory` wipes
the conversation along with what FRIDAY remembers. When a question says something
about you ("I use fish, how do I …", "my editor is Helix"), the answer offers
"Remember: you use fish" (a notification button on Linux, a button on the
Windows answer card); nothing is kept unless you click it. `friday feature
propose-memories off` (Windows: Settings → Features) stops the offers. What FRIDAY remembers about you lives in one plain file you can read and edit,
`~/.config/friday/memory.md` (Windows: `%APPDATA%\friday\memory.md`, or Settings → Privacy, "What FRIDAY
remembers about you"), one `- ` line each; every ask carries it, and the line under an answer says so.
`friday memory` lists it, `friday memory edit` opens it, `friday memory forget <words>` takes a line out, `friday memory refused` shows what FRIDAY chose not to keep and why (never storing secret-like or private content; `friday feature memory-refusals off` stops recording them), and
`friday forget memory` clears it with the rest. Only "remember that …" adds a line ("remember to buy milk" doesn't), anything shaped like
a key is masked before it goes out, and `friday feature memory-file off` stops asks carrying it.
- Past answers are searchable in the FRIDAY drawer.
- Answers come back in the language you asked in, or your OS locale's language when that is unclear and not English (`friday feature reply-in-os-language off`, or Settings → Features on Windows).
