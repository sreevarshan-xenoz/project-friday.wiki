> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Spoken answers (FRIDAY OS)

FRIDAY can read its answers out loud in a small voice that is made on your computer: nothing is sent
anywhere to speak, and it needs no GPU.

```
friday voice speak setup     download the voice once (about 85 MB, checked against a pinned checksum)
friday voice speak on        read every answer aloud (off: friday voice speak off)
friday voice speak voices    the installed voice's names (f1, m1, ...); pick one: friday voice speak voice 1
friday say "Hello"           say something now;  friday say --stop  stops it
```

The installer can talk you through the install too: after the network check it asks (default No) and downloads the
voice into memory for that session only; nothing is kept on the new system.

It speaks a sentence at a time, so you hear the start while the rest is still being made, and skips code
blocks. A new answer replaces the one being read. **Linnet** (`linnet-en-35m` by VoxRT, Apache-2.0) is the
default voice (about 85 MB, pure Rust with `f1` and `m1` and the fastest start to first audio), and you can
switch to Kokoro with `friday voice speak setup kokoro`. Linnet has no built-in text normalisation, so FRIDAY
spells out digits, dates, times, currency, percentages and symbols as words before speaking. Other voices you
can install by name:

- `friday voice speak setup tinyvoca` installs **tiny voca** (Apache-2.0, about 50 MB): the lightest option, a
  4.5-million-parameter voice (Female or Male) that runs inside FRIDAY itself, several times faster than real time
  on a laptop CPU, using FRIDAY's own Rust port of its phonemizer (dizione, Apache-2.0).
- `friday voice speak setup kokoro` installs **Kokoro** (Apache-2.0, about 150 MB), with Bella as the default
  voice and seven more to choose from (Heart, Nicole, Sarah, Sky, Nova, Emma, Isabella). It is the most
  expressive of the voices that run on a laptop, and also the heaviest: it makes speech at about real time on a
  typical CPU, so FRIDAY works on three sentences at once (about 1 GB of memory while it speaks, and a few seconds
  before the first words).
- `friday voice speak setup phonon` installs **Phonon** by Gradium (Apache-2.0, about 100 MB to download, under 300 MB
  of memory while it speaks): small, fast (about nine times faster than it plays on a laptop) and natural, with six
  voices (Zoey, Harper, Everly, Hadley, Hugh, Maeve). Its pace follows the moment (`friday feature voice-dynamic-pace`):
  quick for a short yes, slower for a long or number-heavy sentence, a little slower for a question, and drifting
  toward how fast you talk.
- `friday voice speak setup pocket` installs **Pocket TTS** by Kyutai (weights under CC-BY-4.0, about 100 MB
  to download, a little over half a gigabyte of memory while it speaks): the most natural, human-sounding voice
  here, with two voices (Bria and Loona; the recordings that come with the model, never anyone's own). It makes
  speech faster than it plays, so it keeps up with a conversation.
- `friday voice speak setup kitten` installs Kitten TTS nano (Apache-2.0), and `friday voice speak setup supertonic`
  installs Supertonic 2 (weights under the [OpenRAIL-M licence](https://huggingface.co/Supertone/supertonic-2)).
