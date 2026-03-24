
# Release Notes — v0.1.60
## ReplayGain
ReplayGain is now applied natively within the DSP engine at 64-bit floating point precision, giving significantly better quality than LMS's built-in integer-domain implementation. The engine retrieves track and album gain metadata directly from LMS via a custom JSONRPC handler before the first audio chunk arrives, adding no latency to playback.
The gain resolution logic implements a smart mode that uses album gain when neighbouring tracks share the same album, falling back to track gain otherwise. Spotify tracks are handled separately with a configurable gain offset (default -4.0 dB) to align Spotify's -14 LUFS normalisation with ReplayGain-tagged libraries at -18 LUFS. A fixed fallback gain covers sources that provide no metadata.
Native ReplayGain should be disabled in LMS player settings when this feature is enabled — a warning is displayed in the UI as a reminder.

## Output Gain Optimisation
A new gain calculation framework replaces the previous approach, which was producing incorrect output levels ranging from clipping to significant under-level depending on filter type. The new formula uses a weighted average of the filter's FFT peak gain and RMS gain (weighted 2:4 in favour of FFT peak) as the normalisation reference, combined with the ReplayGain scalar. This naturally compensates for the broadband attenuation that room correction filters introduce without over-compensating on filters with significant boost regions. The Preamp control provides per-filter fine adjustment where needed.

## Headphone Crossfeed
A biquad low-shelf crossfeed processor has been added with four presets — Light, Medium, Strong, and Bonkers — selectable from the Signal section. Crossfeed state is preserved across gapless track transitions via the DSP residuals cache.

## FIR filter strength
A sliding scale can be applied to the FIR filter to reduce its strength. Set it to zero and it is disabled.

## Panel toggles
In order to address shortage of screen space toggles have been added so that panels can be hidden, these toggles are blue as they do not affect content and merely hide it.

## Led meters
When repla-gain is enabled the leds will have different boundaries to reflect the fact that this is the level going to the player and an additional colour - aquamarine has been added to distinguish between gains that are border-line too low.

## UI Changes
* Collapsible sections with localStorage persistence for Presets & Files, Signal, Equalizer, and Import Filters
* ReplayGain controls added to the Signal section including enable toggle, fixed fallback gain, and Spotify gain offset
* Crossfeed selector added to the Signal section
* FIR Strength slider added to the Presets & Files section
* LED clipping indicators in the Signal section header showing Red/Amber/Green/Aquamarine/Blue status for the last 10 tracks
* CSS reorganised into 14 logical sections, fixing several specificity conflicts and table layout issues
* All UI strings externalised to the strings file for consistency and future localisation
* Redundant legacy strings removed from strings.txt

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

# Release Notes — v0.1.51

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
