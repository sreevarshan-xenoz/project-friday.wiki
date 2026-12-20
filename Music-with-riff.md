> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Music with riff

riff is a music player (a separate app that serves a small local control socket). When it
is running, FRIDAY controls it directly instead of pressing the media keys of
whichever player `playerctl` lists first. Say, in a typed ask, by voice or as a goal:

- "play something calm", "play some jazz", "play songs by an artist", "play a song by
  name": riff searches the sources you switched on in riff. If the first result clearly
  matches (or you said "something"), it plays; otherwise FRIDAY lists the top three
  and plays nothing until you say "play 1" (or 2, 3) within ten minutes.
- "pause the music", "resume", "next", "previous", "stop the music", "turn it down",
  "louder", "music volume 30%", "what's playing", "queue <song>" (or `friday music
  queue <song>`). A plain "volume 30" still sets the computer's sound, as before.
- The queue: "what's next in the queue" (or "show the queue", "what song is next"),
  "remove the next song", "remove <song> from the queue", "move <song> to the top of the
  queue", "play <song> next" (or "play 1 next" for one of the choices just offered),
  "skip to <song>" and "clear the queue". A song is named by its title (or artist)
  words and is only moved, removed or skipped to when they match exactly one song in
  the queue: if two match, FRIDAY lists them and changes nothing, so say the whole
  title. Each answer says what it did ("Removed "Blue in Green" by Miles Davis from the
  queue."), and putting a song back is "queue <song>" (or "play <song> next"). "Clear
  the queue" uses riff's own clear; a riff without one is emptied one song at a time
  only when it holds ten or fewer, otherwise FRIDAY says it left it alone. The words
  are strict on purpose: "remove" needs "from the queue", "move" needs "to the top of the
  queue", and "this", "it" and "the chorus" name no song, so a wrong guess never edits
  your queue; "play this next" and a bare "move <window> to the top" go on as before.
  Looking at or editing the queue sends nothing anywhere, so they work in private mode;
  putting a searched song next searches online, so it is refused there like any search.
- `friday music play <what>|pause|resume|stop|next|previous|volume up|down|<0-100>|now`
  does the same from a terminal; `friday music queue` lists the queue, `queue <what>` adds
  a song, and `queue next <what>`, `queue remove [<song>]`, `queue top <song>`, `queue clear` and
  `skip-to <song>` edit it (`queue add <what>` for a title that starts with one of those
  words). `friday doctor` shows "riff: running" or "not running".
- Panic and private mode leave your music playing. `panic-pauses-music` (`friday feature
  panic-pauses-music on`, or Settings, Features; off by default) makes `friday panic on` also
  pause it once, after everything else is stopped: riff if it is running, else the player that
  is playing. `panic off` does not start it again, and a player that will not pause never
  stops panic. On Windows the tray's Stop everything pauses riff the same way.

One-time setup: install and start riff. On FRIDAY OS the installer's Apps step installs it
by default (`riff (music player)`): `friday riff install` downloads riff's own signed
portable release, checks it against the checksum FRIDAY pins, and puts it in
`~/.local/opt/riff` with a `riff` command and a menu entry (no root; if setup could not
download it, FRIDAY offers it at your first login). riff then updates itself with its own
signed updater. Anywhere else run `friday riff install`, or install riff yourself.

riff opens in the tray when you log in: setup's second line there, `Start riff in the tray
at login` (on by default), and later the `riff-autostart` switch (Settings, Features, or
`friday riff autostart on|off|status`) write or remove riff's login entry,
`~/.config/autostart/dev.riff.Riff.desktop`, and riff's own start-in-the-tray setting. That
entry, started by your desktop session, is the only thing that ever starts riff: FRIDAY itself
never does. With riff not running it says "riff isn't running" for a search, and a pause or a
skip goes to the other player as before.

In private mode, and after `friday panic`, FRIDAY keeps riff on your own files. It will not
search for or play online music (riff would reach the network): it says so and nothing is
sent. An online stream that is playing is stopped when private mode turns on
(`friday private on`), when panic does (`friday panic on`; best effort, and only if riff is
running) and at your next music command. "next", "skip to", "play" with no song and
"previous" are refused when they would start an online song: an online song in the queue
counts, and so does a song riff names no source for. riff can't say in advance what
"previous" will land on, so it starts the earlier song and FRIDAY stops it when riff's
answer shows it is online: that song plays for a moment first, which is the one gap here.
A song with no source named, a state riff reports as anything but stopped or paused
(buffering, loading), or no title at all counts as online. Pause, stop,
volume, "what's playing" and a track from your own files still work.
FRIDAY only sends riff your own words, never text from a page or a selection. A plain music
command ("play something calm", "pause", "next", "what's playing") is done by riff alone, as
a typed or spoken ask and as a goal: no model is asked, so neither your words nor the song's
title reach one (with riff not running, a pause or a skip goes to the other player as before).
That holds only when the whole sentence is one music command. If it holds a second
instruction or names an app ("play the song and install Firefox", "play jazz, then email
Bob", "play audio.mp3 in vlc"), or a title with "and" in it ("play Rock and Roll"), it goes
the normal way instead (a model plans it, and anything that needs your OK still asks):
that is the safe cost, so say the title alone ("queue Blue in Green" is one command).
The no-model route is an allow-list: after "play", "queue", "add", "skip to", "remove" or
"move" only letters, digits, spaces, apostrophes and hyphens, at most eight words, none of
FRIDAY's action or app words, and "please", "now" or "thanks" only at the very start or end.
Any other mark (a full stop, a colon, a slash, a plus, a line break, a look-alike such as
"，") sends it the normal way. One thing it cannot see: a second instruction in another
language written as plain words ("play jazz et ferme la fenêtre") looks like a song name, so
it is searched as one. That never carries out the second part (nothing else runs); it is
only ignored.
Everything here is undone by doing the opposite and is listed in `friday actions`.

Switch: `riff-control` (on by default; Settings, Features, or `friday feature
riff-control off`). Off, FRIDAY leaves riff alone and music words go to `playerctl`.
On Windows riff listens on a named pipe (`\\.\pipe\riff`; `RIFF_PIPE` names another, as riff's own `--pipe` does), and FRIDAY talks to it the same way: the same words in a typed or spoken ask or a goal, the same rules, the same `riff-control` switch (Settings, Features). There is no `friday` command there, so the terminal form is `friday-ctl riff play <what>|pause|resume|stop|next|previous|volume up|down|<0-100>|now|queue <what>`, and `friday-ctl check` carries the "riff" line (running, not running, or off) that `friday doctor` has on Linux. With riff not running, a pause, a skip or a resume goes to whichever app is playing, through Windows' own media session, as before. Windows has no instant answers, so a music ask there goes through the goal path, as a typed or spoken goal does. The Windows pet and tray do not show the song that plays yet (their project does not target a Windows SDK version, which the media session needs).
