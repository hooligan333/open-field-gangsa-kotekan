# gangsa

A synth engine of struck metal and wood: gamelan bars and gongs, kalimba, bells and bowls. It comes with ten sounds and a drawn page that shows the bars, the mallet and the ring time.

![gangsa's page on the unit's screen with the saron sound: material dial, mallet 100, decay 87, ombak off](pictures/gangsa-saron.png)

A photo of the unit's screen.

## Pick the engine

`shift` + `T1`

1. Open a synth sound.
2. Hold `shift` and press `T1`. The engine list opens.
3. Pick **gangsa**. The list is sorted by name, so it comes after **fm**.

> The engine is in the list from the first start with the pack.

## Load one of its ten sounds

1. At the first start with the pack, the base writes the ten sounds into the unit's sound list, in a folder **gangsa**.
2. Restart the unit once more. The folder shows after that start.
3. Open the sound list and pick a sound from the folder **gangsa**.

The ten sounds are **saron**, **gender**, **bonang**, **gong**, **kempul**, **gambang**, **mbira**, **bell**, **bowl** and **pair**.

## Play it

1. Play the keys. A held key rings for the **decay** time.
2. Let go. The ring dies away faster, by the **damp** value.
3. Play harder for a brighter sound with a louder click.

Loudness, the envelope and pan are the unit's own, as for every engine. A key struck again while it rings adds to the ring and does not click.

> The sounds are quieter than the stock sounds: they peak at -22 to -25 dBFS at C4, where three stock sounds measured -13 to -17.5 dBFS.

## Open the page

`T1`

Press `T1` for the page. It shows the eight values as set.

![gangsa's page with the gong sound: decay 127, ring 19.9 s held and 16.9 s after key-up](pictures/gangsa-gong.png)

A photo of the unit's screen.

## The four main knobs

- `blue`: **MATERIAL**, 0 to 7
- `ochre`: **MALLET**, soft (duller) to hard (brighter)
- `grey`: **DECAY**, ring time of a held note, 80 ms to 20 s
- `orange`: **OMBAK**, 0 is off, 1 to 127 is the pair's beat, 0.5 to 10 Hz

The material is taken at each strike: turn it while a note rings and the next strike changes, not the ring.

## With shift

hold `shift`

1. Hold `shift`.
2. Turn a knob to set the value.

- `blue`: **DAMP**, how much faster the ring dies after key-up
- `ochre`: **STRIKE**, where the mallet hits, from the centre (hollow) to the edge
- `grey`: **CLICK**, level of the mallet's click
- `orange`: **WIDTH**, stereo spread of the pair

> **WIDTH** is heard only with **OMBAK** on. The page dims it while ombak is 0.

## Choose a material

Turn `blue` to pick one of eight materials.

| # | Name | What it is |
| --- | --- | --- |
| 0 | **saron** | Bronze bar, with a bright click |
| 1 | **gender** | Bar over a resonator: strong, long fundamental with a slow beat |
| 2 | **bonang** | Kettle gong |
| 3 | **gong** | Big hanging gong: low and long |
| 4 | **gambang** | Wooden bars: short and dull, the loudest click |
| 5 | **mbira** | Kalimba or mbira tine |
| 6 | **bell** | Church bell, with a soft hum an octave below |
| 7 | **bowl** | Singing bowl or glass: partials that shimmer |

> Many of the numbers behind the materials are estimates, not measurements of instruments. The mbira's buzz, the gong's swell and pitch glide, and the bonang's rim beating are not modelled.

## The ten sounds

Each sound uses the unit's envelope with an instant attack and a release that outlasts the ring. The ring is for the engine alone, held and tapped.

| Sound | What | Ring held / tapped |
| --- | --- | --- |
| **saron** | The start values | 3.5 s / 1.8 s |
| **gender** | Bar with resonator | 6.2 s / 3.8 s |
| **bonang** | Kettle gong | 4.4 s / 2.3 s |
| **gong** | Octave -2 | 20 s / 17 s |
| **kempul** | Octave -1, gong material | 8.8 s / 7.4 s |
| **gambang** | Wooden bars | 0.56 s / 0.15 s |
| **mbira** | Tine | 2.6 s / 1.0 s |
| **bell** | Church bell | 12 s / 10 s |
| **bowl** | Octave -1 | 16 s / 14 s |
| **pair** | Saron with a strong, wide ombak (7 Hz) | 5.0 s / 2.6 s |

After key-up the unit's own release fades the voice as well, so a tapped note ends sooner than these times.

## Ombak: the shimmer of a pair

Turn `orange` up from 0. A second, detuned bank beats against the first, the way a gamelan pair does. A twin of the instrument is drawn on the page and sways at the beat.

1. Turn `orange` above 0.
2. Hold `shift` and turn `orange` to spread the pair from the centre (0) to left and right (127).

The beat is a constant number of Hz at the fundamental, whatever the pitch. At width 127 each side alone is off pitch by half the beat.

## Play in a gamelan tuning

The unit hands gangsa its pitch already retuned. With the **tuning** pack set to a slendro or pelog tuning, gangsa plays in it with nothing to set here.

## What the page shows

- At the left, **MATERIAL**: a dial whose needle points at the material, its name, and **DAMP** under it.
- **MALLET** in large digits, with **STRIKE** under it.
- In the middle, an instrument with a mallet over it. A red spot on the key shows where the strike hits. The mallet swings at each note.
- Under the instrument, a blade for each partial. Turning material, mallet or strike moves the blades.
- At the right, **DECAY** in large digits, the ring time under it (held and after key-up, such as **3.5/1.8 s**), and **CLICK**.
- **OMBAK**: **OFF**, or the beat in Hz with a meter. **WIDTH** is under it.
- **switched off** in place of the instrument, when the base has switched the engine off for its cost.

> The page shows the values as set. An LFO that moves a value does not move its number.

## Limits

- Up to six voices. Another note on a voice that still rings replaces the ring. The same note struck again adds to it.
- Above 20 kHz a partial is silent, so at very high notes only the fundamental remains.
- The engine needs open-field 0.12 (base 30) or newer. The base switches an engine off only when its renders take too long.
