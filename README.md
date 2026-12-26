# Rare Analogue Synths

Simulated from their schematics by [Ernie Bird](https://imerniebird.com). [Play them here](https://ernie-bird.github.io/rare-analogue-synths-emulated/).

Playable simulations of rare electronic keyboards. The first four come from Soviet and Ukrainian factories. There are no samples in them and no ready-made oscillators or filters. Each page holds the original circuit as a list of parts and works out its voltages tens of thousands of times a second. One of those voltages goes to the speakers.

| Page | Instrument | Sound source |
|---|---|---|
| `em-25.html` | EM-25 (ЭМ-25), string synthesizer, 1980s | one master oscillator and divider chips |
| `simona.html` | Simona, one-note children's synth, Zaporizhzhia, 1990 to 1995 | a 555-type timer chip |
| `emi.html` | EMI (ЭМИ), one-note children's keyboard, around 1987 | two germanium transistors |
| `yunost-75.html` | Yunost-75 (Юность-75), transistor organ, 1970s | twelve oscillators and dividers |

The EM-25 is the most versatile of the four to play. The Simona is the most completely simulated, down to the transistors inside its timer chip.

**Demo:** [em-25-demo.mp3](em-25-demo.mp3), 16 bars of EM-25 brass by Ernie Bird, played and recorded on its page. **Play demo** there plays the same loop live through the circuit, with every slider moving as it was recorded.

Each page also has a schematic with the simulated current moving through it. Everything is plain JavaScript, one self-contained file per synth, and works offline.

**Contents:** [One step of the simulation](#one-step-of-the-simulation) · [Transistors](#transistors) · [EM-25](#em-25-эм-25) · [Simona](#simona) · [EMI](#emi-эми) · [Yunost-75](#yunost-75-юность-75) · [Full and light](#full-and-light) · [The moving schematic](#the-moving-schematic) · [Playing, looping, recording](#playing-looping-recording) · [Accuracy](#accuracy) · [Code](#code) · [Credits](#credits) · [License](#license)

## One step of the simulation

The parts follow a handful of laws:

| Part | Law |
|---|---|
| Resistor | $`i = v / R`$ |
| Capacitor | $`i = C \cdot dv/dt`$ |
| Inductor | $`v = L \cdot di/dt`$ |
| Diode | $`i = I_0 \, (e^{v / V_t} - 1)`$, with $`V_t \approx 26`$ mV for an ideal silicon junction |
| Transistor | two diode junctions, where a small base current steers a much larger collector current |

Kirchhoff's rule joins them: the currents flowing into any point of a circuit add up to zero. Written down for every point, that gives as many equations as there are unknown voltages.

Capacitors complicate this, because their current depends on how fast the voltage changes. So time is cut into short steps of length $`\Delta t`$, usually 5 to 20 microseconds. For comparison, one audio sample at 48 kHz lasts 21. Over one step the capacitor's law becomes

```math
i = \frac{C}{\Delta t}\,(v_{now} - v_{before})
```

which is Ohm's law for a resistor of $`\Delta t / C`$ ohms, plus a term that remembers the previous voltage. Inductors get the same treatment. Every step is then a circuit of resistors, solved by the elimination taught in school algebra.

**A small case.** In the Simona, a 33 kΩ resistor (R10) feeds a 56 nF capacitor (C6). Taken on their own, the resistor's current must equal the capacitor's:

```math
\frac{v_{in} - v_{now}}{R} = \frac{C}{\Delta t}\,(v_{now} - v_{before})
\quad\Rightarrow\quad
v_{now} = \frac{v_{before} + a\,v_{in}}{1 + a}, \qquad a = \frac{\Delta t}{RC}
```

With a step of 10.4 µs, $`a`$ is 0.0056. If 9 V appears at the input, the capacitor reaches 0.05 V after one step, and takes about 180 steps to get 63% of the way. Repeated for a changing input, that one line is a low-pass filter. Its cutoff, 86 Hz, isn't written anywhere in the code.

The formula above slightly flattens sharp resonances. Where that would be audible, the code uses the average of the currents at the start and end of the step (the trapezoidal rule):

```math
i_{now} = \frac{2C}{\Delta t}\,(v_{now} - v_{before}) - i_{before}
```

## Transistors

The equations of resistors and capacitors are straight lines. A transistor's isn't. For every 60 mV more across its base and emitter, about ten times the current flows, so the voltage can't be found by rearranging the formula.

Newton's method gets there by guessing. It computes how far the currents are from adding up to zero, follows the slope of the curve to a better guess, and repeats.

An example with values from the EM-25: 1 V across a 60 kΩ resistor and a silicon junction in series. Both must carry the same current. Starting from a guess of 0.6 V across the junction:

| Round | Guess | Current in the resistor | Current in the junction |
|---|---|---|---|
| 1 | 0.600 V | 6.7 µA | 105.2 µA |
| 2 | 0.576 V | 7.1 µA | 41.4 µA |
| 3 | 0.554 V | 7.4 µA | 18.2 µA |
| 4 | 0.539 V | 7.7 µA | 10.2 µA |
| 5 | 0.533 V | 7.78 µA | 8.05 µA |
| 6 | 0.532 V | 7.79 µA | 7.80 µA |
| 7 | 0.532 V | 7.79 µA | 7.79 µA |

A step seldom starts from such a poor guess. The answer of the previous step is close already, and two or three rounds are usually enough.

One precaution is needed. When a guess is too low, the slope there is nearly flat and points far past the answer, sometimes to a voltage where the exponential overflows. Large jumps upward are therefore cut down to their logarithm.

Real transistors also store a little charge and can't switch in an instant. Where that matters, it is included as extra current proportional to how fast the junction current changes.

## EM-25 (ЭМ-25)

A master oscillator is divided down to every note, and 49 keys with three transistors each decide what gets through. The path of a chord:

**dividers → tone shapers → key transistors → six tone wires → register sliders → chorus → output**

The brass section takes the same six wires through a filter of its own. Everything in the sound path is worked out 192,000 times a second.

### Square waves without rough edges

A divider switches between two voltages, and its edges fall between the steps of the simulation. Rounding them to the nearest step would add false tones that don't belong to the note. Instead, each step gets the wave's average over that step. If an edge falls 30% of the way through, the value is 70% of the way to the new voltage.

### 147 transistors with an exact answer

A capacitor and a diode turn each square wave into a short spike with many overtones, closer to a bowed string. Then three transistors per key pass the note on while the key's own capacitor drains or refills, which is the fade-in and fade-out.

Newton's method for 147 transistors would be slow. But each one is a single junction behind a resistor, and that case has an exact solution. The voltage $`v`$ is shared between resistor and junction:

```math
v = iR + V_t \ln\frac{i}{I_0}
```

Writing the current as $`i = w \cdot V_t / R`$ turns this into

```math
w + \ln w = \frac{v}{V_t} + \ln\frac{I_0 R}{V_t}
```

The right side contains only known numbers. The left side is the same function for every transistor and diode, whatever its values. So $`w`$ is calculated once for 5,442 points, stored, and read from the table afterwards, with an error below 0.05%. It is known as the Wright omega function, a relative of the Lambert W.

For the key transistors, behind their 60 kΩ, it gives:

| Voltage | 0.3 V | 0.5 V | 0.6 V | 1 V | 2 V |
|---|---|---|---|---|---|
| Current | 0.001 µA | 0.58 µA | 1.8 µA | 7.8 µA | 24 µA |

The current starts softly around half a volt and then rises almost in a straight line. That bend shapes the start and end of every note. The entry for 1 V is the same circuit that took Newton's method several rounds above.

### The chorus

Three delay chips pass the sound along a line of 512 tiny capacitors, one place at every tick of a clock. With the clock moving between about 88 and 116 kHz, the delay moves between 5.8 and 4.4 ms. While a delay is getting shorter the pitch rises, and while it is getting longer the pitch falls.

Each line has its own clock, steered by two slow oscillators at about 0.64 and 6.4 Hz. The three lines are a third of a cycle apart. The circuit gets those three waves from one: it delays the first to make the second, and takes the third as whatever makes the sum zero, $`v_3 = -(v_1 + v_2)`$.

At every step a small share of the charge, about 0.0002, stays behind and joins the next sample. Simulating 512 transfers at every tick would be far too slow, but their combined effect can be written down. With $`n = 512 \cdot 0.0002 = 0.1024`$, what comes out is a mix of

```math
e^{-n} = 90.3\% \quad\text{the right sample}, \qquad
n\,e^{-n} = 9.2\% \quad\text{the one before}, \qquad
0.5\% \quad\text{earlier ones}
```

This is the Poisson distribution, the same one that describes how many calls reach a switchboard in a minute. For the ear it is a slight loss of treble.

### The brass filter

Ten transistors are stacked in five pairs, like a ladder. The signal enters at the bottom pair and climbs past four capacitors, one across each rung. Each pair shares one current $`I`$ between its two sides, and the junction law makes the shares follow a tanh curve. For every rung

```math
C\,\frac{dv}{dt} = \frac{I}{2}\left(\tanh\frac{v_{below}}{2V_t} - \tanh\frac{v_{here}}{2V_t}\right)
```

For quiet signals tanh is nearly a straight line, and the rung is an ordinary low-pass filter with a cutoff that depends on the current:

```math
f = \frac{I}{8\pi\,C\,V_t}
```

With the 47 nF capacitors of the original, 1 µA gives 33 Hz, 10 µA gives 326 Hz and 100 µA gives 3.3 kHz. The envelope, the Cutoff slider and the modulator all steer this current. For loud signals the tanh flattens, which rounds off the peaks inside the filter itself.

The Accent slider returns part of the top rung to the bottom. Now each rung depends on the one below, and the lowest depends on the highest, so none can be solved first. A common shortcut is to use the top rung's value from the previous step, but the added delay detunes the resonance. Here the four equations are solved together by Newton's method. Going up the ladder, each correction is written in terms of the still unknown correction of the top rung. At the top, that leaves one equation with one unknown, and the others follow. It takes at most six rounds.

With Accent at 10 the filter can whistle without any key held, as the original does.

### Op-amps

An op-amp is treated as a very fast integrator: its output moves in whichever direction brings its input to zero. It has two limits, 0.5 V per microsecond and 13 V either way. Those limits, not a separate distortion effect, shape its sound when it is overdriven.

### Two real EM-25s

The **Instrument** menu switches between the printed values and two real units, each measured from a video recording. The slider positions were read from the picture and the chords from the sound. The simulation then played the same chords, and the two were compared.

| | Unit 1, worn | Unit 2, well kept |
|---|---|---|
| Pitch | about 25 cents flat, drifting | in tune |
| Chorus oscillators | 0.61 and 6.1 Hz | 0.65 and 6.5 Hz |
| Chorus lines | uneven, one at about half volume | even, with a gentler fast sweep |
| Tone | thin bass, weak 4′ and 2′ on the organ, a little dull | close to the printed values |
| Noise | steady hiss about 44 dB below the playing, faint hum | almost none |

Neither unit has the tone filter of 1985–86. Differences between single keys and the speed of the key envelopes couldn't be measured, and neither could the brass filter of unit 1.

The **Age** slider isn't on the original. It gives every part a small fixed error, always the same one, and adds drift, hum, hiss and leakage. The amounts are estimates.

## Simona

The most complete simulation of the four. Every part is solved, including the inside of the timer chip.

### The oscillator

A capacitor (C1) charges through a row of 31 resistors. Each key connects the battery at a different place in that row, which changes how fast the capacitor fills. The timer chip watches its voltage. At an upper limit the chip starts emptying the capacitor, at a lower limit it lets it fill again, and one round trip is one cycle of the note. If two keys are pressed, the higher one bypasses the resistors of the lower one, so the highest note sounds.

The textbook formula for the period is

```math
T = R_{fill}\,C \ln\frac{V - v_{low}}{V - v_{high}} + R_{empty}\,C \ln\frac{v_{high}}{v_{low}}
```

For the F above middle C, $`R_{fill}`$ is 43.3 kΩ, $`C`$ is 102.7 nF, and the limits are close to 2.96 V and 5.57 V. Filling takes 2.55 ms and emptying 0.32 ms, which gives 348 Hz.

The page doesn't use this formula to make sound. It serves as a check: the simulated circuit comes out at 347.9 Hz, three cents lower.

### Inside the timer chip

The chip is a Soviet КР1006ВИ1, a copy of the 555. It is simulated from the 555's published inner circuit: 24 transistors, 17 resistors and 2 diodes, plus the tiny capacitances between neighboring layers of silicon, a few picofarads each. Together with the parts around it, that makes 32 unknown voltages.

Two properties of the circuit make it affordable in a browser:

- **Most points don't touch.** 32 equations make a table of 1,024 numbers, but only 178 of them are ever used. When a page loads, it finds the order of elimination that keeps this number small and writes out the calculation for this one circuit as about 800 lines of JavaScript, without loops. That runs roughly four times faster than general code.
- **It rests most of the time.** For most of a cycle nothing in the chip moves, and one step per audio sample is enough. When the chip flips, all its transistors change over in about a millionth of a second. If a voltage jumps by more than a volt, or no solution is found, the step is thrown away and taken again in shorter pieces, down to 2.5 nanoseconds. Afterwards the steps grow again.

A cycle of that F takes about 280 steps for 138 audio samples, and about half of them are spent on flips. Placing each flip precisely also keeps the pitch steady. Rounded to the nearest audio sample, high notes would sound rough.

### The amplifier and its Timbre wheel

The amplifier compares its input with a part of its own output and pushes until the two match. The Timbre wheel sits in that return path, in a network of two 15 nF capacitors, a 56 kΩ resistor and the wheel itself. At one frequency the network returns the least, so the amplifier has to push hardest there:

```math
f = \frac{1}{2\pi C \sqrt{R_{15}\,R_{wheel}}}
```

The wheel moves this peak from about 450 Hz to 8 kHz. This gives the Simona its brassy, vowel-like color. In the code there is no filter with a frequency setting, only resistors, capacitors and transistors.

### Battery and speaker

The battery has some resistance inside. A loud note pulls its voltage down, a 220 µF capacitor supplies part of the difference, and since the timer runs from the same battery, the pitch shifts by a few cents.

The speaker isn't a plain 8 Ω resistor either. Its cone is a weight on a spring, and a moving cone generates a voltage of its own. Seen from the amplifier, the weight behaves like a capacitor (199 µF), the spring like an inductor (6.5 mH) and the friction like a resistor (20 Ω). The first two resonate at

```math
f = \frac{1}{2\pi\sqrt{LC}} \approx 140 \text{ Hz}
```

where the load rises to about 27 Ω and the amplifier has much less work to do. These figures are typical for a small speaker, not measured on a Simona.

## EMI (ЭМИ)

The tone comes from two germanium transistors that switch each other off in turn. When one switches on, it pulls down a charged capacitor, which drives the other's base to about −7 V. The capacitor then discharges through the key's resistor until the second transistor switches on and does the same to the first. Another pair does this 6.5 times a second for the vibrato.

The textbook gives the pitch as

```math
f \approx \frac{1}{\ln 2 \,(R_1 C_1 + R_2 C_2)}
```

For the A above middle C, with 10.36 kΩ, 5.6 kΩ and two 0.25 µF capacitors, that is 362 Hz. The simulated circuit plays 440 Hz, more than three semitones higher. The formula assumes that each transistor swings the full 9 V. Here one of them is loaded by the Tuning knob and swings only 6.8 V, and the other capacitor doesn't have time to charge fully, so both waits are shorter.

The schematic gives no values for the key resistors. They were trimmers, set by ear at the factory. The values in the code were found the same way, by adjusting the simulated circuit until each key was in tune.

**The math** takes a different route here than in the Simona. The resistors and capacitors don't change between steps, so their equations are solved once, in the form of a table that says how far every voltage moves for a current pushed in at any point. Only the junctions that conduct at the moment are left to solve at each step. The oscillator runs at four times the audio rate and halves its steps up to six times around each flip, down to 0.08 µs.

Germanium leaks millions of times more current than silicon and conducts from about 0.2 V, not 0.6 V. Both are in the model through one number, $`I_0`$: 1.5 µA here, about a hundred million times the figure for a small silicon transistor.

## Yunost-75 (Юность-75)

### Tuning by counting beats

The factory manual tunes the organ by ear. Starting from A at 220 Hz, each fifth is made slightly narrow, until a given number of beats per second can be heard. The simulation follows the same table. A pure fifth has the ratio 3:2, and beats are the difference between the third harmonic of the lower note and the second of the upper one:

```math
3 f_{low} - 2 f_{high} = \text{beats} \quad\Rightarrow\quad f_{high} = \frac{3 f_{low} - \text{beats}}{2}
```

From A, 0.68 beats give an E of 329.66 Hz. Twelve fifths later the circle is back at A, and every note is within 0.2 cents of equal temperament.

### From squares to a staircase

Dividers only make square waves, which lack every second harmonic. The organ mixes each square with the one an octave above, through 4.3 kΩ and 10 kΩ, in shares of 70% and 30%. The sum is a staircase of four levels, roughly a sawtooth. It brings back the 2nd, 6th and 10th harmonics and so on. The 4th, 8th and 12th are still missing.

Each key joins four resistors to a wire shared by the whole hand. More keys load that wire more heavily, so a chord is quieter than its notes added up.

### The wah

One transistor amplifies, and a T-shaped network of two 10 nF capacitors and a 680 kΩ resistor feeds its output back. A second transistor acts as a variable resistor in the foot of the T. The principle is that of the Simona's timbre filter. With the slider in the middle the peak lies near 2.3 kHz, and with the second transistor shut off, near 250 Hz.

The output depends on the feedback and the feedback on the output. The code tries a voltage at the first transistor's base, checks whether the currents there add up to zero, and corrects it with Newton's method. If the slope ever leads outside the range where the answer must lie, it halves the range and carries on.

### Drum and brushes

The drum is a transistor with a network of resistors and capacitors around it that returns almost as much signal as gets lost. A short pulse sets it ringing at about 62 Hz, and it dies away. The network makes seven equations with seven unknowns. Since none of its values ever change, they are solved once at the start and the solution is reused for every sample.

The brushes are the hiss of a noisy transistor, faded by two capacitors and thinned by three high-pass filters. Random numbers stand in for the hiss.

A trigger circuit starts both. Each cycle of a note pumps a little charge into a capacitor, and at 0.6 V the trigger fires. It can't fire again until the capacitor has drained, so in a connected phrase only the first note gets a drum.

No diagram of this model's tone board turned up, so that part comes from the related Yunost-73. Dividers, preamps and register gates are simulated by what they do, not transistor by transistor.

## Full and light

Every page has two versions of its circuit. **Full** is the one described above. **Light simulation** is for computers that can't keep up. The page switches to it by itself after two seconds of falling behind.

| | What Light does differently | Processor, Full | Light |
|---|---|---|---|
| EM-25 | Half as many steps, simpler diodes, perfect followers and op-amps, a clean chorus | 31–38% | 12–19% |
| Simona | The timer is a switch between two voltages, the amplifier a filter with soft clipping. No battery sag, no push back from the speaker | 41–113% | 6–9% |
| EMI | The oscillator is timed by a table, the amplifier follows a measured curve | 33–43% | about 1% |
| Yunost-75 | Half as many steps | 7–25% | 6–12% |

The figures are shares of one core on a slow test machine. In the notes and chords measured, Light came within 1.5 dB of Full in loudness. The two differ most when the amplifiers distort.

## The moving schematic

The drawing uses the simulation's own numbers. The page records two cycles of the current note, with every voltage and current in the circuit, and replays them hundreds of times slower. Slow parts, such as vibrato and envelopes, are shown as they happen.

Dots are current, wire color is voltage, and the sound path glows red. The dots' speed is logarithmic, one notch faster for ten times the current. Otherwise the output stage would be a blur and the oscillator would stand still. Currents in the wires aren't part of the simulation, so they are worked out from the parts with Kirchhoff's rule.

Black parts are calculated, blue ones are simplified (white and pink in the Modern design), and gray ones are simulated by behavior or not in use.

## Playing, looping, recording

**Keys and MIDI.** Mouse, touch, computer keys, or a MIDI keyboard in Chrome and Edge. The page recognizes the knobs, wheels and pedals of a controller as they move, and any of them can be assigned to any control. A knob that doesn't match the screen takes over gradually, without a jump. The pages share the list of controllers, and each keeps its own assignments.

**Loops.** The loop recorder has 1 to 128 bars, eight meters, a tempo, a click, and layers that can be deleted one by one. It records which keys and knobs move, not the sound. The circuit plays them back live, so tempo, quantizing and sound can change afterwards. On the one-note synths all layers share the single voice.

**Files.** Loops export as audio, either with the last notes fading out or as a seamless loop with the fading end folded into the start, and as standard MIDI files. **Record** saves live playing as 24-bit WAV. Audio is never normalized. Only a file that would clip is turned down as a whole.

**Other programs.** The **Output** menu in Chrome and Edge can send the sound to a virtual audio device such as [BlackHole](https://github.com/ExistentialAudio/BlackHole), which Logic, Pro Tools or Reason see as an input. Browsers list audio outputs only to pages with microphone permission, which is why the menu asks for it. Nothing is recorded from the microphone.

**Two designs.** **Retro** is laid out like a Soviet engineering drawing, in light or dark. **Modern** is the earlier design. Sounds, loops and settings stay in the browser and can be saved as files.

## Accuracy

A schematic describes an ideal instrument. It doesn't give the gain of each transistor, how the trimmers were set, or how the parts have aged. Typical figures fill those gaps, and some values were matched to recordings:

- **EM-25:** chorus depth and overall tone were checked against recordings. Op-amp speed and the filter's trimmer are typical or fitted.
- **Simona:** the tuning capacitor is 2.7% above its printed value, within its 5% rating, and one resistor 2.9% above. The gains of the timer chip's own transistors aren't documented.
- **EMI:** no recording of a real unit was available. The octave and the 9 V supply are assumptions.
- **Yunost-75:** vibrato speed and depth are fitted to recordings, because the printed values give slower rates.

Blocks that hardly affect each other, such as the Simona's timer and amplifier, are solved separately and exchange voltages once per sample.

The result is close to an original, not a copy of one particular unit. Each page lists what was solved, matched and estimated.

## Code

One self-contained file per synth, no build step and no libraries. The files are split into numbered sections:

- **3 PARTS:** component values, numbered as on the schematics
- **4 CIRCUIT:** the math, then one stage of the circuit at a time
- **11 SCHEMATIC:** the moving drawing

The general solver is the `Circuit` class in `simona.html` and `emi.html`. The table function is `omega` in `em-25.html`, and the ladder filter is `brass` in the same file.

## Credits

Schematics and history: [Museum of Soviet Synthesizers](http://www.ruskeys.net/). More sources are linked under **About the original** on each page.

Photos:

- EM-25: Ernie Bird, 2013, assembled from frames of his own video
- The 1965 Yunost: Vladimir Galin, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Exposure_of_outdated_musical_instruments.jpg), public domain, cropped

In the Retro design the instruments keep their original colors. The case designs are new, and the project isn't affiliated with the makers.

## License

Copyright © 2026 Ernie Bird. The code is under the [MIT License](LICENSE): free to use, change and share, as long as the copyright notice stays with it.

Two things are not covered by it: the demo loop, both as `em-25-demo.mp3` and as built into `em-25.html`, and the EM-25 photo. Both are © Ernie Bird, all rights reserved. The 1965 Yunost photo is in the public domain.
