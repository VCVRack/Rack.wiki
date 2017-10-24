# General
Each MIDI module has at least a MIDI **Interface** selector. Selecting the interface is the first step to getting started with Rack and MIDI. 

Additionally, if you want to limit a module to a specific channel, the **Channel** selector gives you an option to select either *All* or a specific channel.

# MIDI to CV 
This module provides an interface for **monophonic** MIDI notes, pitch bend wheel, modulation wheel and aftertouch. 

![MidiToCV](https://github.com/bontric/Rack-MIDICC-Fork/blob/visuals/GIFS/MidiCV.gif?raw=true)

## Outputs
+ **1 V/oct** : -5V to 5V 
+ **Gate** : 10V (on) , 0V (off)
+ **Velocity** : 0V to 10V
+ **Mod Wheel** : 0V to 10V
+ **Pitch Wheel** : -10V to 10V
+ **Aftertouch** : 0V to 10V

**Note** : Aftertouch responds to _channel_ aftertouch (If your controller only supports _note_ aftertouch you need to use the Quad-Midi to CV module)

***

# Quad MIDI to CV 
This module provides an interface for **polyphonic** MIDI notes and aftertouch. 

![REASSIGN](https://github.com/bontric/Rack-MIDICC-Fork/blob/visuals/GIFS/quadMidiREASSIGN.gif?raw=true)

## Outputs
+ **4 x 1 V/oct** : -5V to 5V 
+ **4 x Gate** : 10V (on) , 0V (off)
+ **4 x Velocity** : 0V to 10V
+ **4 x Aftertouch** : 0V to 10V

**Note** : Aftertouch responds to _note_ aftertouch (If your controller only supports _channel_ aftertouch you need to use the Midi to CV module)

## Modes
The _QuadMidi to CV_ interface currently supports three modes (RESET, ROTATE and REASSIGN) which define how the next output is assigned if four notes are held and a 5th note is played.

### RESET
Playing a 5th note will **reset** all notes (_= gate off_) and start with the first:

![RESET](https://github.com/bontric/Rack-MIDICC-Fork/blob/visuals/GIFS/quadMidiRESET.gif?raw=true)

### ROTATE
_Rotate_ through the outputs:

![ROTATE](https://github.com/bontric/Rack-MIDICC-Fork/blob/visuals/GIFS/quadMidiROTATE.gif)

### REASSIGN
_Reassign_ the note which was held the longest:

![REASSIGN](https://github.com/bontric/Rack-MIDICC-Fork/blob/visuals/GIFS/quadMidiREASSIGN.gif?raw=true)

***
# MIDI Trigger to CV
This module lets you assign midi notes to triggers, which will output 10V if the note is pressed and 0V once a note is released.

![](https://github.com/bontric/Rack-MIDICC-Fork/blob/visuals/GIFS/trigger.gif)

## Configure Trigger Number
There are two options:
+ **Manual:** Click the text field above an output and type in the trigger number
+ **Learn:** Right click **and hold** a text field. Play a note on your controller to learn the number for the selected output

***

# MIDI CC to CV
Converts MIDI CC values to CV.

![](https://github.com/bontric/Rack-MIDICC-Fork/blob/visuals/GIFS/midiCC.gif)

## Configure Controller Number
There are two options:
+ **Manual:** Click the text field above an output and type in the controller number
+ **Learn:** Right click **and hold** a text field. Turn a knob on your controller to learn the number for the selected output

## Output Sync
If you load a patch or configure a controller number, your controller might be **out of sync** with the output value. In this case, if you turn your knob, Rack will detect that the controller is out of sync which is then indicated by a red light in the corner of the output. The light will **dim** according to how close you are to the correct output value. If the controller is back in sync with the output you can change the value again.

**Note:** Turn your knob slowly when trying to get back in sync.  

![](https://github.com/bontric/Rack-MIDICC-Fork/blob/visuals/GIFS/midiCCLearn.gif)

***

# MIDI Clock to CV
This module allows you to sync an external midi clock to rack. There are two outputs which can output in different ratios:

![](https://github.com/bontric/Rack-MIDICC-Fork/blob/visuals/GIFS/midiClockPulseAndReset.gif)

## Ratio Selection
You can use a CC value to select the ratios for each output:

![](https://github.com/bontric/Rack-MIDICC-Fork/blob/visuals/GIFS/midiClockCCratio.gif)