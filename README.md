# Analog Tremolo Guitar Effect

This repository contains my personal analog tremolo guitar effect project. The circuit uses an astable multivibrator to blink an LED; the LED illuminates a photoresistor (LDR) which modulates the amplitude of the signal on an operational amplifier, producing a classic tremolo effect.

## What you will find here

- `assets/tremolo-1.mp3` — audio test recording 1 (guitar through the effect)
- `assets/tremolo-2.mp3` — audio test recording 2 (guitar through the effect)
- `assets/tremolo-3.mp3` — audio test recording 3 (guitar through the effect)
- `assets/oscilloscope-astable-output.bmp` — oscilloscope image showing the astable multivibrator output
- `assets/tremolo-schematic.jpg` — full schematic of the circuit

## Schematic

![Schematic](assets/tremolo-schematic.jpg)

If any filenames look different in your local copy, use the exact names present in the `assets` folder.

## How it works (brief)

- An astable multivibrator generates a blinking waveform (see `assets/oscilloscope-astable-output.bmp`).
- The blinking LED illuminates a photoresistor (LDR). The LDR is placed in the amplitude-control part of an op-amp stage.
- As the LED brightness changes, the LDR resistance changes and the op-amp output amplitude is modulated, producing tremolo.

See the full schematic (`assets/tremolo-schematic.jpg`) for component values, wiring, power rails and the exact op-amp used.

## Technical notes

- **Virtual ground:** Resistors `R1` and `R2` form a divider that creates an artificial (virtual) mid-rail reference at approximately 4.5 V. This virtual ground is required for correct operation of the single-supply op-amp stages.
- **Waveform smoothing (C2):** Capacitor `C2` smooths the multivibrator's square output; the oscilloscope image (`assets/oscilloscope-astable-output.bmp`) shows the resulting shaped waveform at the multivibrator output.

![Oscilloscope trace](assets/oscilloscope-astable-output.bmp)
- **Optical isolation:** The LED and the photoresistor (LDR) must be shielded from external light. Enclose the LED and LDR together in a light-tight tube or case so only the LED illuminates the LDR; ambient light will otherwise interfere with tremolo depth and stability.

## Usage / testing

1. Build the circuit on a breadboard or PCB following `assets/tremolo-schematic.jpg`.
2. Power the circuit with the voltages shown on the schematic (observe polarity and safe limits).
3. Important: use two mono 1/4" (6.35 mm) jack sockets — one for the instrument input and one for the output. Connect the sleeve (jack ground) of both jacks to the circuit ground (`GND`), and wire the tip of the input jack to the circuit input and the tip of the output jack to the circuit output. Properly tying both jack grounds to the circuit ground avoids hum and ensures the op-amp reference is correct.
4. Plug your guitar into the input jack, and connect the output jack to an amplifier or audio interface.
5. Adjust the rate and depth controls on the circuit (if present) and record the output to compare with the provided samples (`assets/tremolo-1.mp3`, `assets/tremolo-2.mp3`, `assets/tremolo-3.mp3`).

## Included media

- Audio test files are MP3 recordings of the guitar passed through the finished effect.
- `assets/oscilloscope-astable-output.bmp` is an oscilloscope capture of the astable multivibrator output that drives the LED.

## Notes / credits

This is an original. The schematic, audio samples and oscilloscope image were created during development and testing.
