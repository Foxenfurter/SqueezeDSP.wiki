# Convolution & FIR Impulse Files

## How Convolution Works in SqueezeDSP

### Resampling on First Play

When a track starts, the impulse file is resampled using SoX to match the incoming audio's sample rate:

- A 44.1kHz stream uses a 44.1kHz impulse
- A 96kHz stream uses a 96kHz impulse

The resampled version is **cached**, so subsequent tracks at the same sample rate start faster. A delay on the very first play of a new track is normal behaviour.

**Typical first-play startup times:**

| Hardware | Approximate delay (700kB impulse) |
|---|---|
| Pi 3B | ~30 seconds |
| Celeron N3450 | ~10 seconds |
| Modern PC | 1–3 seconds |

### Impulse Normalisation

The peak of the impulse is measured across both channels. The gain adjustment uses the louder channel as the reference — so if the left channel has a higher peak, both channels are normalised using that value. This preserves the relative balance between channels.

### Gain After Convolution — Important

> **Convolution increases the amplitude of the signal.** Without a reduction in overall gain, clipping is very likely.

Use the **Preamp control** to compensate. A reduction of **-14 to -18dB** is a typical starting point depending on the impulse. Watch the clipping indicator — if it lights up repeatedly, reduce the Preamp further.

### Supported File Formats

| Format | Supported |
|---|---|
| WAV 16-bit | ✅ |
| WAV 24-bit | ✅ |
| WAV 32-bit | ✅ |
| WAV 8-bit | ❌ Silently ignored |
| REW text export (.txt) | ✅ |

> **Note:** 8-bit WAV files are silently ignored. If your impulse file was exported from measurement software and nothing appears to happen, check the bit depth of the export.

## Loading an Impulse File

Impulse files can be loaded in two ways:

1. **Drag and drop** a WAV or REW .txt file onto the drop zone in the settings page
2. **Click "Choose REW or WAV File"** to use the file picker

> **iOS Safari users:** Drag and drop is not supported on iOS. Use the file picker button. Import has been rewritten to improve iOS Safari compatibility, but behaviour may still vary between iOS versions.

## Room Correction Workflow (REW)

1. Measure your room using REW
2. Export the correction filter as a WAV file (24-bit recommended)
3. Load it into SqueezeDSP via the FIR file selector
4. Reduce Preamp by 14–18dB as a starting point
5. Play a track and check the clipping indicator — adjust Preamp until clipping stops

## Windows — Long Filter Limitation

On Windows, FIR filters longer than approximately **0.5 seconds** can cause tracks to be cut off. This happens because the Lyrion Socketwrapper has a timeout that fires approximately 2 seconds after the audio stream ends, before DSP processing has completed on a long impulse. This is a known issue being tracked with the Lyrion core team. If you are affected, try using a shorter impulse file.
