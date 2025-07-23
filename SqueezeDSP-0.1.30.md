# Features as at 0.1.30  
* Basic filters for gain, balance, width, delay (one channel) and a loudness control ( boosts extremes based off listening levels following equal loudness curves)
* Room Correction filter using a wav file
* PEQ filters for Peak, low pass, highpass, highshelf and low shelf.
* Unlimited number of any type of filter may be used
* Import PEQ filters generated as text files from REW by drag drop or file selector
* Import Room Correction Wav files by drag drop or file selector
* Save and load current settings as a preset file
* bypass DSP altogether
* Supports most file formats as inputs
* Supports most media streams as inputs (Spotify, Tidal, Qobuz, Deezer, radio stations etc)
* Outputs to flac or for 16bit as wav files
* Able to pause and restart most streams ( radio stations and wma may be problematic)
* Changes are applied directly to the streams ( radio stations and wma are not supported, and the stream will need to be restarted)
* User Interface simplified and aligned with current design standards
* Old settings formats are converted automatically on load and will continue to work

# Screenshot
<img width="1083" height="1694" alt="image" src="https://github.com/user-attachments/assets/68fcab33-7a2b-4272-af99-00bc6b2a7513" />

<html>
<head>
	
	
	<title></title>
	<meta name="generator" content="LibreOffice 7.0.6.2 (Windows)"/>
	<style type="text/css">
		body,div,table,thead,tbody,tfoot,tr,th,td,p { font-family:"Liberation Sans"; font-size:x-small }
		a.comment-indicator:hover + comment { background:#ffd; position:absolute; display:block; border:1px solid black; padding:0.5em;  } 
		a.comment-indicator { background:red; display:inline-block; border:1px solid black; width:0.5em; height:0.5em;  } 
		comment { display:none;  } 
	</style>
	
</head>

<body>
Setting | Description
-- | --
DSP On/Of | Click the toggle button to enable/disable DS.

Apply | The apply button should highlight amber when a change is made and will need to be pressed in order to apply the change to the DSP engine.
Load Preset | Use the drop-down to select a preset and press the load button to load it. The preset will be applied immediately.
Save Preset | Enter the name of a new preset or use an existing preset name and press save to save it for later re-use
NB the use of presets is optional and is there to create a backup of the current settings so that you may re-use them as the need arises. |  
  |  
Load Fir File | The selected FIR file will be used as the room correction filter, normally this will be a stereio wav file
Levels | led indicatores showing gain of the last 10 tracks played. Colours indicate levels, with blue too low and red too high
Reset | Zeros out all settings
Preamp | set overall gain, used to reduce gain if clipping occurs
Delay | Delays channel by specified amount in ms.
Balance | Reduces gain of 1 channel by specified amount
Width | applies formula that emphasises gain of L and Right channels for positive values or centre for negative
Loudness | Toggle on and an equal loudness curve will be applied to compensate for low level listening.
PEQ Bands | Click on the filter type you want to add and press Add to add it
Filter n | Click on the filter type if you want to change it. Slope type may change if necessary.
  | Click on the x to remove the filter
Filter sliders | Use the slider or text field to change the Frequency, Gain or Q/slope to the desired level
REW or FIR Import | Use the file selector or drag and drop the REW txt file or FIR Wav file. Text filters get loaded and will need to be applied to take effect, Wav files get loaded into the impulse folder and are added to the dropdown.


</body>

</html>

