Welcome to the SqueezeDSP wiki!

# Installation
the plugin is available from the 3rd party plugins list. Select it and apply, the plugin is quite big hence takes a few seconds to download.

The plugin is setup on a per player basis and is available on the extras menu - ****Note for Material Skin users **** you will need to enable the extras menu if you are using Material Skin. 
I have tested the plugin on several hardware setups and with multiple file sources and radio stations - however I can't be sure it will work on your setup.

---

# Current Use
Quick instructions for using the SqueezeDSP
https://github.com/Foxenfurter/SqueezeDSP/wiki/SqueezeDSP-0.1.4x

---

# Trouble-shooting tips
If you hear audio and the clipping "leds" are lighting up then the plugin is in the chain - there may be some specific issues which we can look at later.

---

## File Types Setup
When the plugin is installed it is likely that you will need to amend the file types on the Advanced Settings Menu. This is because the transcoder settings need to be changed for SqueezeDSP to work. The first setting to change is the checkbox  Prefer native format (decoding on the player) whenever possible. This should be set off otherwise formats like flac will bypass DSP. Most of the other settings are amended when SqueezeDSP is installed, but if for example you add spotify after installing SqueezeDSP the setting change will be overridden. Sometimes re-installing SqueezeDSP or restarting the server fixes these issues (re-installing is generally more reliable). If a format really will not play, check to see if any other outputs are enabled and disable them and then retry. If that fails ask for help.

---

## File Type / Transcoding Issues

The plugin creates one transcoding entry per format per player. The conversion list can occasionally accumulate duplicate entries. A **server restart** usually resolves this — it is a known quirk rather than a configuration error.

If a specific format will not play:

1. Check **Settings → File Types** for duplicate or missing entries
2. Verify the C-3PO last executed command includes SqueezeDSP (see above)
3. Re-install SqueezeDSP or restart the server
4. If that fails, post in the forum thread with the C-3PO output

---

## Tracks skipping
You may be able to play flac but not mp3 for example. This is indicative of a file type mapping issue. In this situation I recommend installing the C-3P0 plugin, then go to settings and disable the plugin for the player (unless you are using it for a specific player, disable it for all). The other tabs still work - the most useful is the last executed command tab as this shows you the conversion path actually being used. For example my development install looks like this

`Profile:`


`flc-flc-*-d8:43:ae:4d:e8:a6`
``
``
`Command:`
``
`'
`[flac] -dcs --totally-silent $START$ $END$ -- $FILE$ | [SqueezeDSP] --id="d8:43:ae:4d:e8:a6" --wav=true --wavo=true --d=24| [flac] -cs -0 --totally-silent -`
``
``
`Tokenized command:`
``

`"C:\Program Files\Lyrion\server\Bin\MSWin32-x64-multi-thread\flac.exe" -dcs --totally-silent -- - | "C:\ProgramData\Squeezebox\Cache\InstalledPlugins\Plugins\SqueezeDSP\Bin\SqueezeDSP.exe" --id="d8:43:ae:4d:e8:a6" --wav=true --wavo=true --d=24| "C:\Program Files\Lyrion\server\Bin\MSWin32-x64-multi-thread\flac.exe" -cs -0 --totally-silent -`
``

As you can see SqueezeDSP is in the command path.

If you don't see this, it is possible that the setup hasn't worked for this player/file type. You can check the details in Settings -> File Types. At this point you may want to post a question.

## No DSP Effect — Verifying the Chain is Active

A quick way to confirm DSP is active is to apply a **High Pass filter at 2000Hz** and a **Low Pass filter at 4000Hz**. This produces a noticeable "transistor radio" effect. If you can hear it, SqueezeDSP is in the signal chain. Remove the filters once verified.

For a more detailed view, install the **C-3PO plugin**, go to its settings, and check the **Last Executed Command** tab. You should see `SqueezeDSP` in the pipeline, for example:

```
flac -dcs --totally-silent -- - | SqueezeDSP --id="xx:xx:xx:xx:xx:xx" --wav=true --wovo=true --d=24 | flac -cs -0 --totally-silent -
```

If SqueezeDSP does not appear, check **Settings → File Types** for the relevant format.

---

## SqueezeDSP log
The log file is in the same folder as the main server log. This can be found under Settings -> Information next to the heading Lyrion Server Log File (Formerly Logitech Media server). For example on my windows pc the log file is in C:\ProgramData\Squeezebox\Logs and is called squeezedsp.log
A normal entry will look similar to this
`2025-01-14 13:01:34.606195 d8:43:ae:4d:e8:a6 16/44100 PCM => 24/44100 PCM TRIANGULAR, preamp -0.1 db, internal gain -14.1 dB`
`2025-01-14 13:06:09.740873 d8:43:ae:4d:e8:a6 13579254 samples, 275170.231 ms (36.0816 init), 1.119 * realtime, peak -0.6831 dBfs`


## Lyrion Server Log
The SqueezeDSP setup script and calls to the SqueezeDSP convolver are logged in the main Lyrion Server log and can be searched for using SqueezeDSP as a key-word. By default I am only logging errors here so anything reported is likely to be problematic. 

---

## Replay Gain Interaction

SqueezeDSP sits in the transcoding path **before** replay gain is applied. It manages the gain introduced by convolution on top of whatever replay gain will be applied later. This means overall volume may appear lower than expected when replay gain is enabled. This is by design.

---





 

