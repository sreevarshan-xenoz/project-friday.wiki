> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Notes of a call (Linux)

`friday meeting start` transcribes what the computer plays (the other people on a call) here with whisper, as captions do; nothing of the audio leaves, and the audio is not kept (unless you turn on speaker labels, below). `friday meeting stop` turns it into decisions, to-dos and open questions: with a local model nothing is sent, otherwise the transcript's text goes to your AI provider after you say yes. They're kept as the project's thoughts and with your answers, named by the hour ("Notes from the 3pm call"), so `friday answers search 3pm call` or asking "what did we decide in the 3pm call?" finds them. `friday feature meeting-notes off` stops keeping them with the answers.

## Who said what (opt-in, Linux only)

Off until you set it up and turn it on. It adds "Speaker 1", "Speaker 2" to the lines of a call's notes:

```
friday voice speakers setup   download the program and model once (about 113 MB, each checked against a pinned checksum)
friday voice speakers on      turn it on (off: friday voice speakers off; status: friday voice speakers status)
friday meeting start          ... the call ...
friday meeting stop           works out the speakers, writes the notes with labels
friday meeting speakers rename 1 Priya    rename "Speaker 1" in the newest meeting's notes only
```

Plain words: **this keeps a temporary recording of the call on this computer until the notes are written, then deletes it. Nothing leaves the computer.** So "the audio is never kept" is true everywhere except for a meeting started with this switch on. The recording is a private file (owner only) in FRIDAY's state folder; it is deleted when the notes are written, when anything fails, when the speaker program takes too long, when you press `friday panic`, when private mode comes on during the call (private mode also records nothing and labels nothing), when you turn the switch off, and at the next start of a meeting or of FRIDAY if a crash left one. No voiceprint is kept and no name is ever guessed from a voice: you can rename a label for one meeting's notes, and that is the only place the name goes.

How it works: speech.cpp's `speech diarize` with NVIDIA's Nemotron 3 Diarization model (MIT program, OpenMDW-1.1 model) runs once, when the meeting ends, as a plain program on that recording: no server, a clean environment, a temporary home folder, a time limit and a cap on what it may print. Setup is the only time anything is downloaded, and the files are checked again before every run. If the program is missing, fails, takes too long or its answer does not fit the recording, the notes are written without labels and one line at the top says so.

Limits, honestly:

- It labels by voice difference, so two similar voices can merge into one speaker. In a test, a voice that was only pitch-shifted to fake a second person was not told apart (a real second person would differ more, but treat the labels as a guess).
- It is meant for a handful of speakers (up to eight).
- It was tested only on synthetic English clips (two clearly different voices: all six turns right). Real calls (compressed audio, background noise, overlap, an accent) are not measured yet.
- Each caption line gets the speaker who talked most during it; a line that spans two people gets one label.
- Labels say "Speaker N", never a name.
- Not on Windows yet.

The Features switch is `meeting-speakers`.
