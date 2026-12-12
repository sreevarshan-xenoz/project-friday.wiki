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
