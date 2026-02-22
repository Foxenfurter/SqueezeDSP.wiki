# Skipping Remote Flac Streams Qobuz, Tidal Deezer etc
## Status
This feature is now in production code

## Background
The number one issue people dislike is that streams of flac from major music services cannot be restarted from pause and instead processing moves to the next track. The same is true if the track position is changed by clicking on the progress bar. Whereas the native transcoder does not do this.

I have found (after a huge amount of research and testing) that it is possible to pause, skip etc if the flac output is set to raw and the DSP engine is modified to accept raw format and read in the channels, bitdepth and sampling rate from Lyrion Servers tag extraction. The issue then becomes one that the end of the stream is not detected so there is a lengthy silence at the end of the track. This seems to be because the c# DSP engine builds a large buffer and processes everything in the buffer. It is tricky to let the downstream components of the DSP know that the stream is now read and this is what the size is as these settings seem to be locked at run-time.

I don't think it is worth investing time in addressing this in the C# Processor, because it is more a sticking plaster solution and the investigation has shown me how slow the processing is and changing this would be a big job.

## Proposal
So in the Golang processor. I need to add a raw PCM reader and ensure that go-channel processing handles an abrupt end of stream gracefully.

### Implementation
Transcoder settings will look similar to this:

`flc flc * d8:43:ae:4d:e8:a6`
	`# IFT:{START=--skip=%t}U:{END=--until=%v}`
  `[flac] -dcs --force-raw-format --endian=big --sign=signed  $START$ $END$ -- $FILE$ | [SqueezeDSP] --id="d8:43:ae:4d:e8:a6" --wav=false --be=true --r=$SAMPLERATE$ --b=$SAMPLESIZE$ --c=$CHANNELS$  --wavo=true --d=24 |  [flac] -cs -0 --totally-silent -	`

I have tried several variations of reading in a raw stream output by flac:

`flc flc * d8:43:ae:4d:e8:a6`
	`# FRI`
	`[sox] -t flac $FILE$ -t raw -B -b $SAMPLESIZE$ -e signed-integer - | [SqueezeDSP] --clientid="d8:43:ae:4d:e8:a6" --samplerate=$SAMPLERATE$ --be=true --bitsin=$SAMPLESIZE$ --channels=$CHANNELS$ --formatin=PCM --formatout=PCM --bitsout=24 | [sox] -t raw -r $SAMPLERATE$ -e signed -b 24 -c $CHANNELS$ -L - -t flac  -C 0 -`

Problem encountered - stream terminates early

`flc flc * d8:43:ae:4d:e8:a6`
	`# FRIT:{START=--skip=%t}U:{END=--until=%v}`
	`[flac] -dcs --force-raw-format --endian=big --sign=signed $START$ $END$ -- $FILE$ | [SqueezeDSP] --clientid="d8:43:ae:4d:e8:a6" --samplerate=$SAMPLERATE$ --be=true --bitsin=$SAMPLESIZE$ --channels=$CHANNELS$ --formatin=PCM --formatout=PCM --bitsout=24 | [sox] -t raw -r $SAMPLERATE$ -e signed -b 24 -c $CHANNELS$ -L - -t flac  -C 0 -`

again stream terminates early

`flc flc * d8:43:ae:4d:e8:a6`
	`# IFT:{START=--skip=%t}U:{END=--until=%v}`
	`[flac] -dcs --force-raw-format --endian=big --sign=signed $START$ $END$ -- $FILE$ | [SqueezeDSP] --clientid="d8:43:ae:4d:e8:a6" --samplerate=$SAMPLERATE$ --be=true --bitsin=$SAMPLESIZE$ --channels=$CHANNELS$ --formatin=PCM --formatout=WAV --bitsout=24 | [flac] -cs -0 --totally-silent -`

again stream terminates early


# Complexity of Saving Settings
## Status
This feature is available in release 0.1.30 and above 

## Background
The original Inguz DSP was built to integrate into the displays of touch etc and this meant a slightly clunky real-time interface. This interface has been replicated onto the web page, where every setting change no matter how small is immediately sent to the server and as confirmation the whole set of settings is reloaded back to the Web UI. At the same time the DSP engine attempts to reload these settings, but because the processor runs ahead of real-time it does not apply the settings in real time. So the process of managing settings is overly complex based on Use-Cases that don't work. Also setting logic is required in 3 places, on the Web UI when building and reacting to controls, on the server when setting values sent through from the Web UI and on the Processor to read and action the Settings.

## Proposal
Settings will be built on the WebUI and sent through to the server as a single JSON object. The server will simply save these values to the settings file. Adjusting a setting on the WebUI will result in a change to the settings data structure held in the controls.js (javascript library). The user will need to press an apply button for these settings to be saved to the server. This should reduce the chattiness of process. I have yet to decide whether to reload the settings or simply return success / failure. Probably the Latter.

# Dynamic Application of New Settings
## Status
This feature is available in release 0.1.30 and above 

## Background
At the moment it is not possible to reliably make a change to the settings and hear that change take effect on the audio in near real-time. This is because the settings changes are detected in the DSP processor and reloaded with at least 2 limitations
1. Processing does not occur in real-time but instead as fast as the Processor can manage, hence the Processor may have processed significantly more of the current song than the user has listened to (or even all of it) meaning that there is a large delay before the changes take effect
2. Reloading Settings into an ongoing DSP Process may cause errors with convolution and hence new FIR filters may not be applied correctly

## Proposal
If I can get pausing and restarting to work across all significant sources, and I can simplify Saving of settings so that they are less frequent. It should be possible to Save Settings -> Pause player -> Restart player from within the plugin script. Restart causes a new instance of the DSP engine to be called which reloads all the settings. The benefits of this are that it is conceptually relatively simple to do (no file watchers and handling complex rebuild of filters etc) and should happen in real-time from the users perspective. 

I will need to confirm that Pausing and Restarting the player is as simple as issuing 2 commands (it may be much more tricky than this)

# Replay Gain
## Status
This feature is still under consideration

## Background
When applying PEQ filters and any other convolution it is necessary to reduce the Gain of the audio and this can sometimes be over aggressive.
I have been asked whether it is possible to take over replay gain duties and ensure that quiet tracks are not over quietened. If that make sense

## Proposal
It may be possible to read in the track gain via the client and adjust then use this as the basis of changing the amount of gain that the convolution applies. I am not sure whether it is desirable to build this feature into the DSP processor itself though seems like poor design. Get your replay gain settings right. Tweak the gain in the settings.

It may be preferable to tweak the gain based upon the levels of the last tracks output - I think it would make sense to do this on the UI. Have an option to monitor and adjust gain read in the levels and calculate a new gain setting based on previous levels. Write these to the convolver gain (i.e. Hidden settings) so the user still keeps control of the volume through the preamp.

# Android
## Background
It is possible (who knew) to run LMS on Android, but at the moment DSP does not work.

##
The difficulty is testing, because I really need to test on 64 bit arm android, which is tricky to do. I will also need to ensure that the binary is built for the right OS/Architecture and that this is detected in the script.