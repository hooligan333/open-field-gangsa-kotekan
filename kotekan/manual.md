# kotekan

A sequencer for the synth. Hold one key, the pokok, and kotekan weaves the two interlocking parts of Balinese kotekan around it: polos, the lower part, and sangsih, the upper part. It only makes notes, so any synth sound works. It is made to play gangsa's sounds.

![kotekan's page on the unit's screen while a figure plays: two lanes of dots and a gangsa with a mallet](pictures/kotekan-telu-playing.png)

A photo of the unit's screen.

## Switch it on

1. On the synth, open the list of sequencers and pick **kotekan**. Pack rows come after the unit's seven.
2. Press the sequencer key to switch it on. Press it again to switch it off.
3. The page shows the style, the map, the rate and the clock. With no key held it reads **HOLD A KEY: THE POKOK**.

![kotekan's page with no key held: telu, selisir, 4 steps a beat, own 100.00, parts both](pictures/kotekan-page.png)

A photo of the unit's screen.

> While the sequencer is off, the page reads **OFF: SEQ KEY STARTS IT**.

## Hold a key

1. Hold a key. It is the pokok, snapped to the nearest of the map's five keys.
2. The figure starts at the next step and runs on the unit's tempo.
3. Keys and MIDI notes work alike. The notes go out over MIDI as well.

Polos plays at your velocity and sangsih an eighth softer.

## Move to another key

1. Press another key, before or after letting go of the old one.
2. The figure keeps its beat and heads for the new tone.
3. The new tone arrives at the start of the figure's next cycle, which falls on a beat.

> Press the next key early in the cycle, so the style can head for it.

## Let go

Let go of every key. Every note ends at once and nothing hangs. If you press a new key before the next step, the figure carries on toward it.

## Hold

`orange`

1. On kotekan's page, click `orange`: press it and let go without turning it. **HOLD** shows at the bottom.
2. Press a key and let it go. The figure plays on with no key down.
3. Press another key to move the figure to it.
4. Click `orange` again to switch hold off. With no key down, every note ends at the click. With a key down, the figure plays on until you let go.

![kotekan's page with hold on: HOLD in red at the bottom, between KEPT and PARTS](pictures/kotekan-hold.png)

The page as the pack draws it, rendered on a computer (not a photo).

> Hold is off at every start and is not kept with the tape. Turning `orange` still picks the parts.

## Choose a style

`blue`

Turn `blue` for the **STYLE**:

- **nyog cag**: the two parts take turns, one tone each, along a scale-wise line
- **norot**: both parts strike one tone together, three steps before the pokok arrives
- **telu**: a cell of three adjacent tones; both parts strike the middle one
- **empat**: the same walk over four tones; sangsih strikes the top tone with polos's lowest

## Choose a map

`ochre`

Turn `ochre` for the **MAP**, the five keys the figure uses:

- **selisir**: C D E G A
- **tembung**: F G A C D
- **sunaren**: G A B D E
- **black**: the black keys C# D# F# G# A#

With the **tuning** pack on a pelog layout, the first three maps are the pelog modes of those names. On a slendro tuning, a map gives slendro's five tones. With no tuning the maps are pentatonic scales.

## Choose a rate

`grey`

Turn `grey` for the **RATE**: 2, 3, 4, 6 or 8 steps to the tape's beat.

A cycle is four steps at 2, 4 and 8, and six steps at 3 and 6. The pokok always arrives on a beat (at 8 steps, on a beat or its half).

## Choose the parts

`orange`

Turn `orange` for the **PARTS**:

- **both**: polos and sangsih
- **polos**: the lower part only
- **sangsih**: the upper part only
- **+pokok**: both, and the pokok is struck an octave below the held key at the start of each cycle

> A knob stops at the ends of its list.

## What the page shows

- A gangsa with two mallets, one for each part. A mark on its rail shows the pokok.
- Two lanes of dots over two cycles, sangsih above and polos below. The mark under the lanes is the step now.
- A one-octave keyboard at the lower left, with the map's keys dotted and the pokok marked.
- The clock at the top right: **TAPE** with the tape's tempo, **OWN** when the tape stands still, **MIDI** on a MIDI clock, and **NO CLOCK** before the first tick after power-on.
- **NO TICKS: PRESS PLAY** when a key is held and no tick has come for half a second.
- **KEPT** at the bottom, once the settings are kept with the tape.
- **HOLD** at the bottom while hold is on.

## What is kept

The four settings are kept with the tape, not with the synth sound. A tape with no settings of kotekan's starts at telu, selisir, 4 steps a beat, both.

## Start on the beat

1. The steps follow the firmware's beat count, which starts where `play` is pressed.
2. Press `play` with the tape standing on a beat line to put the steps on the metronome's click.
3. Started in the middle of a beat, every step is off the click by that much. Pressing `play` again moves the grid again.

> Switched on while the tape already plays, kotekan's cycles may start on the off-eighth. Press `play`, or `stop` and `play`, once to lock it.

## Limits

- Synth only. It does not run while the unit is on the drum.
- The octave keys move only keys pressed afterwards, not the figure already playing.
- With **+pokok**, a figure note that is the very note the pokok rings on is not struck again: that step is silent.
- The telu and empat tables come from a published source. The nyog cag and norot rows are reconstructions, and how a style heads for a new tone is a design choice. No gamelan player has checked any of it.
- Ubit-ubitan, angsel breaks and the cross-rhythm variants are not there.
- After a sound is loaded with a key held, the steps the unit skipped during the load all come at once.
