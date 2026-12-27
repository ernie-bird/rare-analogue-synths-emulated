# Rare Analogue Synths

[![Drawings of the EM-25, Simona and Yunost-75 keyboards next to part of a circuit diagram](social-preview.png)](https://ernie-bird.github.io/rare-analogue-synths-emulated/)

Rare electronic keyboards that can be played in a web browser, simulated from their schematics by [Ernie Bird](https://imerniebird.com).

**[Play them here](https://ernie-bird.github.io/rare-analogue-synths-emulated/)**, or listen to a [recording of the EM-25](em-25-demo.mp3).

| Instrument | What it is | Page |
|---|---|---|
| EM-25 (ЭМ-25) | Soviet string synthesizer with organ and brass sections, 1980s | `em-25.html` |
| Simona | One-note children's synth from Zaporizhzhia, Ukraine, 1990 to 1995 | `simona.html` |
| EMI (ЭМИ) | Soviet one-note children's keyboard, around 1987 | `emi.html` |
| Yunost-75 (Юность-75) | Soviet transistor organ with wah, drum and brushes, 1970s | `yunost-75.html` |

## What the pages do

- **Play** with a mouse, touch, computer keys or a MIDI keyboard. The knobs and sliders of a MIDI keyboard can be assigned to any control. MIDI works in Chrome and Edge.
- **Watch the circuit.** Each page has a schematic that shows the current moving while a note plays, slowed down enough to follow.
- **Record loops** in layers, including knob movements, and export them as audio or MIDI files.
- **Record audio** as a 24-bit WAV file.
- **Save sounds and loops** in the browser or as files.

The EM-25 page also has a **Play demo** button, which plays a loop by Ernie Bird through the simulated circuit.

## How the simulation works

Most software instruments either play back recordings or use general-purpose oscillators and filters. These pages contain a list of the original parts, such as resistors, capacitors and transistors, together with how they are connected. While a note plays, the program calculates the voltages in that circuit tens of thousands of times a second, and the voltage at the output becomes the sound.

The calculation relies on two well-known rules:

1. **Each part has a known relation between voltage and current.** For a resistor this is Ohm's law, where the current equals the voltage divided by the resistance.
2. **The currents flowing into any point of a circuit add up to zero.** This is Kirchhoff's current law.

Applying both rules to every point in the circuit gives a set of equations, and solving them gives the voltages.

### Capacitors

A capacitor stores charge, so its voltage depends on what happened a moment earlier. The program divides time into very short steps, usually 5 to 20 millionths of a second, and at each step it calculates how much every capacitor has charged or drained. Pitch, filtering and fading all come from this charging and draining.

### Transistors

The current through a transistor rises very steeply with voltage, and an extra 0.06 volts gives about ten times more current. Because of this, the equations have no simple direct solution. The program makes an estimate, checks how far the currents are from adding up to zero, and corrects the estimate until the error is negligible. This is known as Newton's method, and it usually takes two or three rounds, because the result of the previous step is a good starting point.

## The instruments

### EM-25

One oscillator is divided down to produce every note. The notes start as square waves, and a small circuit for each one turns them into narrower pulses with more overtones, which sound closer to bowed strings. Three transistors under each key then fade the note in and out.

- **Key transistors.** There are 147 of them, which would be slow to solve with repeated estimates. Each one sits behind a resistor, and for that arrangement the answer can be calculated in advance. The program stores the answers in a table and looks them up while playing.
- **Chorus.** Three chips delay the sound by about 5 milliseconds, by passing it along a row of 512 small capacitors. Two slow oscillators vary the delay, which moves the pitch slightly up and down and makes one note sound like several players. The simulation includes the small amount of charge that is lost along the row, which softens the high frequencies.
- **Brass filter.** This is a ladder filter made of ten transistors and four capacitors. The amount of current running through it sets how bright the sound is. The Accent slider feeds part of the output back to the input, so every part of the filter affects every other part, and all of them are solved together 192,000 times a second.

The **Instrument** menu offers the values printed on the schematic and two real EM-25s, one worn and one in good condition. Their tuning, chorus speed, tone and noise were measured from video recordings and compared with the simulation playing the same chords.

### Simona

This is the most complete simulation of the four, because every transistor is calculated, including the 24 inside the timer chip that produces the tone.

- **Pitch.** A capacitor charges through a row of 31 resistors. When it reaches a certain voltage the timer chip empties it, and the cycle starts again. Each key connects to a different place in the row, which changes how quickly the capacitor charges and therefore the pitch.
- **Timer chip.** The chip is inactive for most of each cycle and then switches in about a millionth of a second. The program takes much shorter steps during the switch, down to a few billionths of a second, and returns to longer ones afterwards.
- **Timbre wheel.** The wheel changes the resistance in a small network around the amplifier, which makes one range of frequencies louder than the rest.
- **Battery and speaker.** A loud note lowers the battery voltage a little, which also shifts the pitch by a few cents. The speaker is modeled as a coil attached to a moving cone, because the amplifier behaves differently with a real speaker than with a plain resistor.

### EMI

Two germanium transistors switch each other on and off to produce the tone, and two more produce the vibrato. The rest of the circuit, including the speaker amplifier, is also calculated transistor by transistor.

The standard formula for this type of oscillator predicts 362 Hz for a key that plays 440 Hz in the simulation. The formula assumes that both transistors use the full battery voltage, while in this circuit they use less. The simulation accounts for the difference because it calculates the actual voltages.

The schematic gives no values for the 23 key resistors, since they were adjusted by ear at the factory. Here they were chosen by tuning the simulated circuit.

### Yunost-75

Twelve oscillators are divided down to all the octaves. They are tuned with the table in the factory manual, which gives the number of beats per second that should be heard between pairs of notes.

- **Tone.** Each note is mixed with the one an octave higher, which adds overtones that a square wave doesn't have.
- **Wah.** This is an amplifier with a filter in its feedback path, and a transistor changes which frequency stands out.
- **Drum.** A short pulse makes a circuit ring at about 62 Hz and fade out, much like a drum skin.
- **Brushes.** These are filtered noise that fades out. The original gets the noise from a transistor, and the simulation uses random numbers.

The diagram of the tone board could not be found, so that part is based on the related Yunost-73.

## Accuracy

The simulations use the values printed on the schematics wherever they were available. Other values had to be estimated or matched to recordings:

- The schematics don't give the exact properties of each transistor, so typical figures are used.
- The Simona's tuning capacitor is set 2.7% above its printed value, which is within the tolerance of the part.
- No recording of a real EMI was available, so its octave and its 9-volt supply are assumptions.
- The vibrato speed and depth of the Yunost-75 are matched to recordings.
- Parts that only switch or divide, such as the divider chips in the EM-25, are simulated by their function. The preamps and dividers of the Yunost-75 are treated the same way.

Two units of the same instrument also differ from each other, so the result should be close to an original without matching any particular one. Each page lists what was calculated, matched and estimated.

## Light simulation

The full simulation needs a reasonably fast computer. **Light simulation** is a simplified version for slower ones, and the page switches to it automatically if the sound can't keep up. In the notes and chords that were measured, its loudness was within 1.5 dB of the full version. The largest differences are in distorted sounds.

## Code

Everything is written in plain JavaScript. Each synth is a single HTML file that also works offline, with no libraries and nothing to build. The files are divided into numbered sections, and these three describe the circuit:

- **3 PARTS** lists the component values, numbered as on the schematics.
- **4 CIRCUIT** contains the calculations, with comments that explain the math in more detail.
- **11 SCHEMATIC** draws the moving diagram.

`emi.html` has the smallest circuit and is the easiest one to read first.

## Credits

Schematics and history come from the [Museum of Soviet Synthesizers](http://www.ruskeys.net/). More sources are linked under **About the original** on each page.

- EM-25 photo: Ernie Bird, 2013, assembled from frames of his own video
- 1965 Yunost photo: Vladimir Galin, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Exposure_of_outdated_musical_instruments.jpg), public domain, cropped

The instruments keep their original colors in the default design, but the case designs are new. The project isn't affiliated with the makers.

## License

Copyright © 2026 Ernie Bird. The code is available under the [MIT License](LICENSE), which allows anyone to use, change and share it as long as the copyright notice is included.

The license does not cover the demo loop (`em-25-demo.mp3` and the copy built into `em-25.html`) or the EM-25 photo. Both are © Ernie Bird, all rights reserved.
