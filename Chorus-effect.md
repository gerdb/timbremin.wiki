The timbremin offers a digital chorus effect to generate a richer sound.

## Chorus algorithm

![power supply](https://raw.githubusercontent.com/gerdb/timbremin/master/pics/chorus_algorithm.png) 

Schematic representation of the implemented algorithm

## Description of the used parameters
All parameters could be set via the console or by the CONFIG.TXT file on a USB stick.
The value range of all parameters is always 0..1000.

#### CHORUS_DELAY
Size of both delay lines from 0ms .. 42ms
#### CHORUS_FEEDBACK
Feedback value from 0% .. 97%. A larger feedback value generates a spooky sound.
#### CHORUS_MODULATION
Modulation depth of the LFO from 0% .. 20%. Set it to 0 to disable the LFO modulation. If you play the theremin with a slight vibrato you do not need a LFO modulation.
#### CHORUS_FREQUENCY
LFO frequency from 0Hz .. 10Hz.
#### CHORUS_INTENSITY
Intensity of this chorus effect from 0% .. 100%. 

To disable the chorus effect, set both, the **CHORUS_INTENSITY** and also the **CHORUS_FEEDBACK** parameter to 0.

