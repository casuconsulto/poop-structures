# poop structures

a live-coding music language — a small DSL (domain-specific language)
for writing songs as text and hearing them play in the browser, built
to be used every day: a song a day, in a language worth enjoying. its
premise is that notes and audio are both first-class citizens: you can
program patterns (loops, conditionals, functions) and also capture a
sound as a precomputed sample with its timing metadata attached, so it
stays explorable like it was still being synthesized.

the name is a typo for "loop structures" that was funnier than the
original and therefore kept. canon.

## scope

what's built is the smallest honest proof: an editor plus playback
in the browser. you edit the song text, it re-parses on every
keystroke, and a good edit is adopted at the next bar boundary
while the music keeps playing; a broken edit shows a warning and
the last good version keeps playing. the long design spec
([SPEC.md](SPEC.md)) describes the larger language — recording,
deterministic rendering, freeze/bake, the full IDE; this build is
the editor-and-playback core of it.

preview (staging copy, the only deployed copy):
https://poop-structures.preview.casuconsulto.click

## what the proof does

a song is lane-lines of plain text. a header sets tempo/key/seed, drum
lanes are grids of cells, and the bass lane is scale degrees:

```
tempo 140 key f# minor seed 7
#div=1/16
kick:  9... ..9. 9... ..9.
snare: .... 9... .... 9...
hat:   o.o. o.o. o.oa o.o> ramp up
bass notes 1 . . 1 . . b3 . 5 . . 1' . . 5 3
bass voice saw distortion 0.4 porta 0.5
hat rotateBy: 2 thinEvery: 3
```

- grid cells: `.` empty, `0`–`9` velocity, `o` a single hit, `a`–`h`
  repeated hits within the cell, uppercase accents, `>` a rush of
  accelerating hits, `~` a swung pair, `-` a tie; `ramp up`/`ramp down`
  scale velocities across the row
- pitch is scale degrees against the song's key and scale (major,
  minor, dorian, phrygian, lydian, mixolydian, locrian,
  harmonic-minor, chromatic,
  and the pentatonics), not absolute note names
- programmatic lines send messages to a lane (`rotateBy: 2`,
  `thinEvery: 3`, `reverse`); the parser knows each message's arity and
  never guesses
- playback is Web Audio, synthesized in the page — no samples, no
  server, no build step

## structure

```
index.html       the page: editor, play button, beat dots
app.js           playback engine + live-edit adoption at bar boundaries
parser.js        pure parser (no dom, no audio) — song text to song value
parser.test.mjs  node tests for the parser
SPEC.md          the full design spec: decisions separated from proposals
```

## run / test

serve the directory statically and open it (audio needs a user gesture,
so press play):

```
python3 -m http.server 8000
# then open http://localhost:8000
```

parser tests, with node:

```
node --test parser.test.mjs
```

## related

- [SPEC.md](SPEC.md) — the design: oz's decisions in one section,
  tacitus's proposals (not decisions) in another

## glossary

| term | meaning |
|---|---|
| oz | the maintainer |
| tacitus | the maintainer's AI agent |
