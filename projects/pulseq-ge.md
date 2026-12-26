# MRI sequence development with Pulseq and GE simulation

**Offline engineering study** · MATLAB, Pulseq, radial CEST-MRF

In radial MR fingerprinting, the sequence changes the preparation of the signal and the direction of sampling over time. To interpret the resulting measurements, the reconstruction needs to know which readout belongs to each preparation and slice.

## What I worked on

I adapted a radial CEST-MRF sequence in MATLAB with Pulseq and tested it in a GE simulation environment. When a gradient changed too quickly for the simulator’s configured limits, I adjusted the ramps and checked how the change affected timing.

## What I checked

- **Timing** — compare the programmed events with the simulator’s playback timing.
- **Readout order** — trace the order of measurements and slices across repeated simulations.
- **Reproducibility** — compare independent runs of the same sequence.

These checks evaluate the sequence in software. Scanner performance, acquired signal quality and clinical use are outside the scope of this work.

[Related work on reconstruction](movienet.md) · [Back to portfolio](../README.md)
