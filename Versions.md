# Release Notes — v0.1.50

## UI / Cosmetic Changes

- Added **Help button** on the DSP setup screen — links directly to the wiki
- Added **Clear Log button** — deletes the log file and clears the clipping level indicators
- Added **Ko-fi donation button** — donations now accepted

## Bug Fixes & Behaviour Changes

- **HLS streaming** — now supports dynamic filter changes as well as pause and restart without needing to re-start the stream
- **Default Q values** for Low Pass and High Pass filters have been corrected — this is a tuning fix to produce a mathematically correct filter response
- **Import REW / FIR file** — rewritten to improve compatibility with Safari on iOS
- **New players** now default to **bypass mode** on first setup

## Known UI Issues (to be fixed in a future release)

- When a new player is first started, bypass mode should hide all other settings but currently does not do so immediately
- Preamp and other controls should show correct default values when DSP is first enabled — currently they do not

## Core Engine — Major Rewrite

This is the most significant under-the-hood change to date.

### FFT Performance

The core convolver has been substantially rewritten. The key bottleneck in convolution is the FFT (Fast Fourier Transform). A custom minimal FFT library has been written, based on ArgusDusty FFT, with the following improvements:

- **Twiddle factors are now cached**, eliminating repeated calculation
- **Optimised for small/medium length calculations** (< 16,386 samples) — runs substantially faster than the previous `scientificgo` library in this range
- A **partitioned FFT** approach is now used rather than a single large block
- Audio is processed via a **ring buffer**, minimising data discarded following FFT/InverseFFT cycles

**Net result:** The convolver runs approximately **2x faster** across all sample rates. CPU load during streaming is halved. **192kHz audio now runs comfortably on a Pi 3B.**

### Cold Start Optimisation

The process of starting a new track (loading and building the filter) has been significantly improved:

- Filters are now combined using an **IIR calculation** rather than a full convolution — much faster
- The max gain of the final impulse is calculated directly from the partitioned FFT buffer
- Rather than normalising the impulse, the **inverse of the MaxGain** is applied during the gain stage
- **Cold start is now approximately 10x faster**

### Important Note on Output Gain

Users upgrading who use a **linear phase impulse** may notice a difference in output gain. Minimum phase impulses are unchanged. This was investigated using reference convolver code and the new result has been verified as correct — the old convolver was introducing errors.

> **Linear phase** = the impulse peak is delayed (not at the very start of the file)
> **Minimum phase** = the impulse peak is at the very start of the file

# Release Notes — v0.1.50 0.1.51

## Under the hood
An enhancement to the foxFFT library gives a further significant boost to performance up to 80% faster, output is unchanged
large code cleanup focussed on standardising buffer sizes based of a new library call - buffers are based of ProcessingMode (streaming or realtime) and sample rate. This means that the buffers for the Decoder and Convolver will be sized similarly and it is easy to see where they are set
Multiple changes to make code maintenance simpler

## New Installs/Players
* Default mode is bypass so if a new player with no setup is played it will work in bypass even if there is no configuration setup
* If the player is loaded into the UI it will create an initial configuration also setup to work in bypass mode
* If the player is activated default preamp, width, balance and delay filters will be created which have no audio effect. The player will no longer be in bypass mode but the sound will not be changed
Any changes to these and other filter settings will then behave predictably

## PEQ Graph
Cleaned up code around graph refreshes so it runs a bit more quickly

## New feature autoEQ headphone filter integration - experimental
I have added a dropdown next to the REW import area which will search the autoEQ headphone filter database for any headphone you type in (requires 3 characters), just select it and then approve the import and it will be ready to use in the filters list.
