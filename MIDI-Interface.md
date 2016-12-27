Currently only MIDI input is supported, which converts hardware MIDI keyboard notes to a virtual gate and pitch CV source in *Rack*.

The note C4 (MIDI note 60) produces a pitch output voltage of 0V. Each additional octave up or down adjusts the voltage by ±1V, and each semitone adjusts by ±1/12V.

The gate output is 5V when a key is pressed and 0V when released.