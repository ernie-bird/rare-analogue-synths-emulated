# Rare Analogue Synths

[![Drawings of the EM-25, Simona and Yunost-75 keyboards next to part of a circuit diagram](social-preview.png)](https://ernie-bird.github.io/rare-analogue-synths-emulated/)

Electronic keyboards, a drum synthesizer and a small kit synthesizer that can be played in a web browser, simulated from their schematics by [Ernie Bird](https://imerniebird.com).

The aim of the project is to reproduce each original circuit as closely as the available schematics and recordings allow. The simulations are built from the individual components of each instrument. Between 88% and 100% of the parts in each schematic are calculated individually, and 77% in the PAiA Gnome, which uses more simplified transistors.

**[Play them here](https://ernie-bird.github.io/rare-analogue-synths-emulated/)**, or listen to a recording of the [EM-25](em-25-demo.mp3) or the [Rokton](rokton-demo.mp3).

| Instrument | What it is | Page |
|---|---|---|
| EM-25 (ЭМ-25) | Soviet string synthesizer with organ and brass sections, 1980s | `em-25.html` |
| Rokton (Роктон) | Soviet drum synthesizer with seven pads and 16 rhythms, 1980s (experimental) | `rokton.html` |
| Simona | One-note children's synth from Zaporizhzhia, Ukraine, 1990 to 1995 | `simona.html` |
| EMI (ЭМИ) | Soviet one-note children's keyboard, around 1987 | `emi.html` |
| Yunost-75 (Юность-75) | Soviet transistor organ with wah, drum and brushes, 1970s | `yunost-75.html` |
| PAiA Gnome | American kit synthesizer played on a strip, from 1974 | `gnome.html` |

## What the pages do

- **Play** with a mouse, touch, computer keys or a MIDI keyboard. The knobs and sliders of a MIDI keyboard can be assigned to any control. MIDI works in Chrome and Edge.
- **Watch the circuit.** Each page has a schematic that shows the current moving while a note plays, slowed down.
- **Record loops** in layers, including knob movements, and export them as audio or MIDI files.
- **Record audio** as a 24-bit WAV file.
- **Save sounds and loops** in the browser or as files.

The EM-25 page also has a **Play demo** button, which plays a loop by Ernie Bird through the simulated circuit. The front page has a recording of that loop, and eight bars of the Rokton that repeat until stopped.

## How the simulation works

Each page contains a list of the original parts, such as resistors, capacitors and transistors, and how they are connected. While a note plays, the program calculates the voltages in that circuit tens of thousands of times a second, and the voltage at the output is sent to the speakers. No recordings of the instruments are used to make the sound.

The calculation uses two rules from electronics:

1. **Each part has a known relation between voltage and current.** For a resistor this is Ohm's law, where the current equals the voltage divided by the resistance.
2. **The currents flowing into any point of a circuit add up to zero.** This is Kirchhoff's current law.

Applying both rules to every point in the circuit gives a set of equations, and solving them gives the voltages.

### Capacitors

A capacitor stores charge, so its voltage depends on what happened a moment earlier. The program divides time into steps of about 5 to 20 millionths of a second, and at each step it calculates how much every capacitor has charged or drained. The filters and fades work this way, and so does the pitch of the Simona, the EMI and the Rokton.

### Transistors

In a transistor, an extra 0.06 volts between two of its pins (base and emitter) gives about ten times more current. Because of this relation, the equations for the whole circuit can't be solved in one step. The program makes an estimate, checks how far the currents are from adding up to zero, and corrects the estimate until the error is below a set limit. This is called Newton's method. It usually takes two or three rounds, because each step starts from the result of the previous one.

## From the schematic to the code

The brass filter of the EM-25 is shown below in three forms: the original sheet, the drawing on the page and the code. It has five pairs of transistors, D13 to D17, stacked like a ladder, with the capacitors C18 to C21 between them.

**1. The original schematic.** Part of the brass board, from the service documentation of the EM-25. The capacitors are marked 0.047 мкФ, which is 47 nF.

<img src="em-25-filter-schematic.jpg" width="330" alt="Scan of the original schematic of the EM-25 brass filter">

**2. The drawing on the page.** The same parts while a note plays. The dots show the current. The resistors that supply the steady voltages are left out here, and D11 and D12 are drawn as one amplifier.

<img src="em-25-filter-drawing.png" width="600" alt="The same filter as drawn on the EM-25 page, with dots showing the current">

**3. The code.** Each `tanh` describes how one pair of transistors divides its current. Each line with an `m` belongs to one capacitor and shows how far the latest estimate is from the right answer. The program corrects the estimate a few times for every step of the sound.

```js
// the printed value, in section 3
C18: 47*nF,   // C18 to C21, the ladder

// the calculation, in section 4 (shortened). x1 to x4 are the voltages across C21 to C18
const x0 = (vIn + held) / unit + this.ladderError - back * x4, t0 = Math.tanh(x0);
const t1 = Math.tanh(x1), t2 = Math.tanh(x2), t3 = Math.tanh(x3), t4 = Math.tanh(x4);

// how far each rung misses: x = memory + g * (tanh below - tanh here)
const m1 = memory[0] + g * (t0 - t1) - x1;
const m2 = memory[1] + g * (t1 - t2) - x2;
const m3 = memory[2] + g * (t2 - t3) - x3;
const m4 = memory[3] + g * (t3 - t4) - x4;
```

The scan also shows how the sheets had to be interpreted. The second voltage from the top looks like 8 V. The resistors R65 to R68 are all 1 kΩ, so the voltages between them have to be evenly spaced: 7.5, 6, 4.5, 3 and 1.5 V. The simulation uses 6 V.

## The instruments

### EM-25

The circuit is simulated very closely, with 94% of the parts in the schematic calculated individually. The remaining parts are mostly divider chips, electronic switches and the resistors of a fixed voltage supply.

One oscillator is divided down to produce every note. The notes start as square waves, and a small circuit for each one turns them into short pulses, which have more overtones. Three transistors under each key then fade the note in and out.

- **Key transistors.** There are 147 of them. Each one is connected through a resistor, and for that arrangement the current can be calculated in advance. The program stores the results in a table and looks them up while playing, which takes less time than repeated estimates.
- **Chorus.** Three chips delay the sound by about 5 milliseconds, by passing it along a row of 512 small capacitors. Two slow oscillators vary the delay, which moves the pitch slightly up and down. The simulation also includes the charge that is lost along the row, which slightly reduces the high frequencies.
- **Brass filter.** This is a ladder filter made of ten transistors and four capacitors. The amount of current running through it sets how many high frequencies pass through. The Accent slider feeds part of the output back to the input, so the parts of the filter depend on each other and are solved together, 192,000 times a second.

The **Instrument** menu offers the values printed on the schematic and two real EM-25s, one worn and one in good condition. Their tuning, chorus speed, tone and noise were measured from video recordings and compared with the simulation playing the same chords.

### Rokton

This simulation is experimental, and its sound may still change.

The Rokton has five drums with the same circuit, a cymbal and a hi-hat. All seven are calculated all the time, each with its own component values.

- **Hit.** The pad's voltage is amplified, and a capacitor holds its peak until the next hit. This sets the loudness.
- **Envelope.** Another capacitor fills within ten milliseconds and then empties through the Length knob. Both the loudness and the pitch follow its voltage. The transistor in this path limits the current, so the sound first fades in a straight line and then in a curve. The same shape is visible in recordings of a real unit.
- **Tone.** A capacitor charges and discharges at an even rate, which gives a triangle wave. A pair of transistors rounds it into something close to a sine wave.
- **Noise.** A chain of 18 memory cells produces a pattern that repeats about every twelve seconds. The noise filter has no capacitors. It uses two amplifiers that are deliberately slow, and the Filter knob sets how slow they are.
- **Cymbal and hi-hat.** Ten square waves, each a semitone from the next, are amplified until they clip, and a filter keeps only the highest part.
- **Rhythms.** The 16 rhythms were stored in a memory chip whose contents aren't documented. They are taken from the notation that came with the machine. The rhythm unit and the loop recorder share one tempo.

### Simona

This is the most detailed of the simulations. It calculates every transistor, including the 24 inside the timer chip that produces the tone, and it also includes the effects of the battery and the speaker. The chip's inner circuit is taken from the published diagram of the 555, which it copies.

- **Pitch.** A capacitor charges through a row of 31 resistors. When it reaches a certain voltage the timer chip empties it, and the cycle starts again. Each key connects to a different place in the row, which changes how quickly the capacitor charges and therefore the pitch.
- **Timer chip.** The chip is inactive for most of each cycle and then switches in about a millionth of a second. During the switch the program shortens its steps to as little as 2.5 billionths of a second.
- **Timbre wheel.** The wheel changes the resistance in a small network around the amplifier, which sets the frequency that the amplifier makes loudest.
- **Battery and speaker.** A loud note lowers the battery voltage a little, which also shifts the pitch by a few cents. The speaker is modeled as a coil attached to a moving cone, because its resistance to the amplifier changes with frequency. The values are typical for a small speaker and were not measured on a Simona.

### EMI

Two germanium transistors switch each other on and off to produce the tone, and two more produce the vibrato. The rest of the circuit, including the speaker amplifier, is also calculated transistor by transistor.

The standard formula for this type of oscillator predicts 362 Hz for a key that plays 440 Hz in the simulation. The formula assumes that both transistors use the full battery voltage, while in this circuit they use less. The simulation accounts for the difference because it calculates the actual voltages.

The schematic gives no values for the 23 key resistors, because each one was adjusted individually. The values used here were found by tuning the simulated circuit.

### Yunost-75

Twelve oscillators are divided down to all the octaves. They are tuned with the table in the factory manual, which gives the number of beats per second that should be heard between pairs of notes.

- **Tone.** Each note is mixed with the one an octave higher, which adds overtones that a square wave doesn't have.
- **Wah.** This is an amplifier with a filter in its feedback path, and a transistor changes which frequency stands out.
- **Drum.** A short pulse makes a circuit oscillate at about 62 Hz and fade out.
- **Brushes.** These are filtered noise that fades out. The original gets the noise from a transistor, and the simulation uses random numbers.

No diagram of the tone board was found, so that part is based on the Yunost-73, a related model.

### PAiA Gnome

The Gnome has no keys. A metal probe slides along a strip of conductive vinyl, and a button triggers the sound.

- **Strip.** The strip and four resistors divide the 18 volts of the batteries, and the place of the probe decides how much of it reaches the oscillator, the filter or both. The note marks on the page are calculated from these voltages.
- **Oscillator.** A capacitor charges and discharges at an even rate. The Skew knob changes the balance between the two, which turns a triangle into a ramp and a square wave into a narrow pulse. Its highest note comes out at 6,040 Hz, and the published descriptions give 6,000 and 6,500 Hz.
- **Filter.** It lets a band of frequencies through. A field-effect transistor works as a resistor that a voltage can change, and this moves the band. Seven points of the circuit are solved together at every step.
- **Envelopes.** There are two with almost the same circuit, one for the filter and one for the loudness. The one for the filter can restart itself, which makes the sound sweep again and again.

Five of the starting sounds follow knob drawings in Brice Ward's *Electronic Music Circuit Guidebook*. The internal trimmers are set the way PAiA's assembly manual describes.

## Accuracy

Each synth starts from its schematics, and from its manual where one was found. Most of the schematics come from the [Museum of Soviet Synthesizers](http://www.ruskeys.net/). Part numbers and values are copied from the sheets, and the code uses the same numbers, so a part can be looked up in both.

The simulations use the values printed on the schematics wherever they were available. Other values had to be estimated or matched to recordings:

- The schematics don't give the exact properties of each transistor, so typical figures are used.
- The Simona's tuning capacitor is set 2.7% above its printed value, which is within the tolerance of the part. One resistor, R33, is set 2.9% above its printed value to bring the highest notes into tune.
- No recording of a real EMI was available, so its octave and its 9-volt supply are assumptions.
- The vibrato speed and depth of the Yunost-75 are matched to recordings, because the printed values give a slower vibrato than the recordings have.
- In the Rokton, the pitches of the ten cymbal tones were measured in a recording, because the table for the divider chips isn't published. One hi-hat resistor, the slight unevenness of the tone, its highest note, the trimmers of the drum presets and the balance between drums and cymbals are also set to match recordings.
- In the Gnome, the strength of the noise, the transistor that tunes the filter, the resistance of the strip and the grading of its Range knob are estimates. For the resistor R63 the book prints 470 kΩ and the manual 1 MΩ, and the manual is followed.
- Parts that only switch or divide, such as the divider chips in the EM-25, are simulated by their function. The preamps and dividers of the Yunost-75 are treated the same way.

### How much of each circuit is calculated

This table counts the resistors, capacitors, transistors, chips and other components drawn in the schematic on each page. Calculated parts follow their own electrical laws, and the remaining ones are simplified or replaced by a description of what they do.

| Instrument | Parts drawn | Calculated |
|---|---|---|
| Simona | 126 | 100% |
| EMI | 69 | 99% |
| Rokton | 164 | 96% |
| EM-25 | 300 | 94% |
| Yunost-75 | 186 | 88% |
| PAiA Gnome | 149 | 77% |

The EM-25 and Yunost-75 schematics show the path of one key, not all the keys. The Rokton schematic shows one drum, the cymbal and the hi-hat, and leaves out the timers, the logic gates, the rhythm unit and the power supply. Counted over all the original sheets, its percentage would be lower. In the Yunost-75, amplifiers such as the preamps are each drawn and counted as one simplified part, although the original uses several components for them. In the Gnome, transistors and diodes that only switch or pass a voltage on are simplified, and so are three of its four amplifiers. The percentages describe how much of the circuit is calculated, and they don't measure how similar the sound is.

### Comparison with recordings

- **Simona:** nine notes were compared with a recording of a real instrument. After the overall tuning was matched, each note was within 12 cents of the recording, where 100 cents is one semitone. The loudness of the individual overtones differed by 3 to 4 dB on average, after correcting for the frequency response of the recording. The positions of the wheels in the recording aren't known, so they were estimated.
- **EM-25:** two real units were compared with the simulation playing the same chords, and the differences in tuning, chorus, tone and noise are available in the **Instrument** menu.
- **Yunost-75:** the overtones and the vibrato were checked against a recording.
- **Rokton:** the factory sounds are set to match one real unit, heard in a [video by Hainbach](https://www.youtube.com/watch?v=mHP_kItWZiw). Recordings of other units were used for comparison. The results are in the table below.
- **EMI:** no recording was available for comparison.
- **PAiA Gnome:** only videos were found in which it is heard through a loudspeaker, so the sound can't be compared closely. The notes in them lie within the range of the simulation. The simulation was also taken through most of the test steps in the assembly manual, and it behaved as described.

#### Rokton in detail

| Part | Compared with the recordings |
|---|---|
| Falling drum | Pitch within a third of a semitone and loudness within 1 dB at every point measured |
| Factory snare | Loudness within about 2 dB, averaged over eight parts of the sound and the first tenth of a second |
| Factory toms | Pitch within 0.7 of a semitone, and mostly within 0.3 |
| Factory bass drum | Pitch within about a semitone after the first hundredth of a second, where it starts 1.5 semitones lower than the original |
| A Samba with all the drums | Loudness within about 2 dB on average, and about 5 dB above 8,000 Hz |
| Parts of the video that weren't used for the matching | Loudness within 4 to 5 dB on average, while the rhythms are being switched |
| Noise filter | Shape within 2 to 3 dB at most frequencies |
| Cymbal | The ten pitches were measured from a recording |
| Rhythms | Taken from the printed notation. Two notes of Slow rock are missing from the paper and were guessed |
| Response to the strength of a hit | Not documented, so it is estimated |

The knob positions in the recordings aren't known, so the best fitting ones were searched for. Some values were also set from the same recordings, which means this isn't an independent test.

Each page lists what was calculated, matched and estimated.

## Light simulation

**Light simulation** is a simplified version for computers that can't run the full one in real time. The page switches to it automatically when that happens. In the notes and chords that were measured, its loudness was within 1.5 dB of the full version. The largest differences are in distorted sounds. The Rokton and the Gnome take less work to calculate and have only the full version.

## Code

Everything is written in plain JavaScript. Each synth is a single HTML file that also works offline, with no libraries and nothing to build. The files are divided into numbered sections, and these three describe the circuit:

- **3 PARTS** lists the component values, numbered as on the schematics.
- **4 CIRCUIT** contains the calculations, with comments that explain the math.
- **11 SCHEMATIC** draws the moving diagram.

`emi.html` has the smallest circuit.

## Credits

Most schematics and the history of the Soviet instruments come from the [Museum of Soviet Synthesizers](http://www.ruskeys.net/). The schematics of the Gnome come from Brice Ward's [*Electronic Music Circuit Guidebook*](https://www.worldradiohistory.com/BOOKSHELF-ARH/Technology/Technology-General/Electronic-Music-Circuit-Guidebook-Brice-Ward.pdf), and its parts list from PAiA's [assembly manual](http://www.paia.com/manuals/docs/Gnome_assembly_200.pdf). More sources are linked under **About the original** on each page.

- EM-25 photo: Ernie Bird, 2013, assembled from frames of his own video
- 1965 Yunost photo: Vladimir Galin, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Exposure_of_outdated_musical_instruments.jpg), public domain, cropped

The instruments keep their original colors in the default design, but the case designs are new. The project isn't affiliated with the makers.

## LLM disclaimer

Under the direction of Ernie Bird, who also tested the results, published schematics, service manuals and data on electronic components were analyzed, taken apart and turned into code with the assistance of large language models (LLMs).

**The sound is not generated by AI.** All the math is hard-coded in plain JavaScript, where anyone can read it, with comments that explain each step. While you play, your browser calculates the sound from the circuit equations. **The pages contain no AI model and don't connect to one, and they don't use samples of the instruments.**

**The author does not support AI-generated music.**

## License

Copyright © 2026 Ernie Bird. The code is available under the [MIT License](LICENSE), which allows anyone to use, change and share it as long as the copyright notice is included.

The license does not cover the EM-25 demo loop (`em-25-demo.mp3` and the copy built into `em-25.html`), the Rokton demo (`rokton-demo.mp3`) or the EM-25 photo. All three are © Ernie Bird, all rights reserved. It also doesn't cover the scan of the original schematic (`em-25-filter-schematic.jpg`), which comes from the factory documentation.
