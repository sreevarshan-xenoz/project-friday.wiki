> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Without a model

Some things FRIDAY does itself and sends nowhere: volume, mute, do not disturb,
battery, timers, opening Wi-Fi settings. The answer says
"On this computer · nothing was sent".

Under the `instant-answers` switch (with arithmetic and unit conversions) it also
answers "what time is it" and "what's the date", runs media words through
`playerctl` ("play", "pause", "play/pause", "next", "skip", "previous", "last track",
"stop the music") and sets the screen's brightness through `brightnessctl`
("brightness 40%", "brightness up", "brightness down", in steps of 10 points, never
below 5%). Without `playerctl` or a running player, or without `brightnessctl`
or a backlight, the question goes on to the model as before. "undo" puts the
brightness back. The time follows the shell's 12/24-hour setting.

On Windows the tray answers battery, timers, the Wi-Fi, Bluetooth and sound
settings pages and "what did I miss" itself, and under the same `instant-answers`
switch (Settings, Features) the time, the date, arithmetic and percentages
("what's 15% of 80"). Numbers follow the computer's own decimal mark, on Linux too: with
a dot, a dot is a decimal point (also a leading one, `1 + .5`) and a comma only a thousands group (1,500;
`0,500` is not one); with a comma mark, a sum with a dot or a comma in a number goes to the model. On Linux a
language that is set but not installed, or anything other than C, POSIX or English, counts as an unknown mark, so
such numbers go to the model too. A date written like a sum ("2026 - 11 - 22") goes to the model.
If the settings file cannot be read, these instant answers are off and the model answers. The time follows the PC's 12 or 24 hour setting. Volume,
media keys, brightness, reminders, unit conversions and notes still go the normal
way there. The panic switch stops these answers too; private mode does not, since
nothing is sent. Both platforms are tested against one list of phrases,
`tests/fixtures/instant-answers.json`.
