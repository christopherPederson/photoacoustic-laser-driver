# Photoacoustic 450 nm Laser Driver

A high-power 450 nm laser driver that produces **high-resolution audio at a distance** using the
[photoacoustic effect](https://en.wikipedia.org/wiki/Photoacoustic_effect). The laser is aimed at an absorbing target, and the beam's intensity is modulated with an
audio signal so that the target itself becomes the speaker, with no wires or electronics at the
sound source. Because the sound pressure follows the absorbed optical power, the driver has to
switch amps of laser current cleanly at rates far above the audio band. This board does that with
a pulse-density-modulated (PDM) bitstream at 5.12 MHz, which gives 128× oversampling of a 20 kHz
audio band.

## The board

A compact (40 × 70 mm, 6-layer) driver board for an Osram **PLPT9 450MD_E** blue laser diode.
A GaN low-side switch fires the diode with fast, high-current pulses, a programmable
buck-boost sets the diode supply from 4 V to 24 V, and an STM32U5 generates the pulse train,
including a PDM bitstream mode that lets the laser output follow an audio signal.

Designed in KiCad 10. Board revision: **V1 (2026)**.

<p align="center">
  <img src="docs/images/render_iso.png" width="720" alt="3D render of the laser driver board">
</p>

| Top | Bottom |
|:---:|:---:|
| <img src="docs/images/render_top.png" width="340"> | <img src="docs/images/render_bottom.png" width="340"> |

> [!WARNING]
> This board drives a multi-watt 450 nm laser diode (Class 4). Direct or reflected beam exposure
> can cause permanent eye damage and burns. Use wavelength-rated eye protection, an interlock and a
> beam dump. This repository is shared for reference only, with no warranty of fitness or safety.

## Block diagram

<p align="center">
  <img src="docs/images/block_diagram.svg" width="900" alt="Block diagram of the laser driver">
</p>

## How PDM carries audio on the laser

Driving amps of laser current in a linear, analog way would leave the switch dissipating most of
the power and would be hard to make fast. Instead of varying the current, the board switches the
laser fully on
or fully off 5.12 million times a second and encodes the audio in **how densely the on-pulses are
packed**. This is pulse-density modulation (PDM), the same 1-bit format used by digital MEMS
microphones and class-D audio.

1. **Audio in.** The STM32 takes an audio sample stream (up to 20 kHz bandwidth).
2. **1-bit modulation.** A sigma-delta modulator turns each audio sample into a run of on/off
   bits at 5.12 MHz, 128 bits per 20 kHz audio period. A loud positive swing produces mostly
   ones, a negative swing mostly zeros, and silence an even 50/50 mix. The bits are clocked out
   of an SPI MOSI pin straight into the LMG1025 gate driver, so each bit is one laser pulse.
3. **Averaging by the target.** The absorbing target heats and cools far too slowly to follow
   individual 195 ns pulses. It responds only to the average optical power over many pulses, and
   that average traces the original audio waveform.
4. **Noise out of the audible band.** The modulator deliberately pushes its switching and
   quantization noise up into the hundreds of kHz to MHz range. That energy sits far above human
   hearing (20 kHz) and is further smoothed out by the target's thermal response, so what you hear
   is the clean audio band.

<p align="center">
  <img src="docs/images/pdm_explained.png" width="820" alt="Audio tone, PDM bitstream, averaged optical power and spectrum">
</p>

## Simulation

`sims/Laser Sim.asc` simulates the pulse loop (EPC2051 + PLPT9 model + parasitic inductance) over a
100 ns pulse. The PLPT9 diode model is a simple fitted SPICE model included here. The vendor
transistor models are not redistributable, so download them before running:

- EPC2051: [EPC LTspice GaN library](https://epc-co.com/epc/design-support/device-models)
  (`EPCGaNLibrary.lib`, `EPC2051.asy`, `EPCGaN.asy`)
- SSM6K341NU: [Toshiba product page](https://toshiba.semicon-storage.com/) → SPICE model
  (`SSM6K341NU.mod`, `SSM6K341NU.asy`)

Place the files next to `Laser Sim.asc`.

## License
This work is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You are free to use, share and adapt it for non-commercial purposes with credit; commercial use requires permission. See [LICENSE](LICENSE).

## Author
Chris Pederson
