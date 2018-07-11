AKS1 has six edit panels which allow you to control parameters which control the sound characteristics of each sound preset. This section provides a high level overview of each panel, and then detailed information about each parameter or control in a panel.

<a id="main"></a>**MAIN** (Oscillators):

<a id="fx"></a>**FX** (Effects):

<a id="seq"></a>**SEQ** (Sequencer/Arpeggiator):

<a id="tune"></a>**TUNE** (Tuning):

<a id="pad"></a>**PAD** (Performance):

**_@aure @analogcode /// Question: Are the performance pads assignable to other settings ala volume, fx, etc? ///_**

While the PAD view, there are two onscreen pads which allow you make live performance adjustments to the current sound. These pads are also a quick way to alter your sound on the fly to see which settings sound best to your ear. As you adjust the location of the pad target (the small orange rounded square in each pad) will follow your finger, you can see the adjustment values in the header, and hear the sound changing if you are holding any notes down. You will know the PAD is working as a "hyperspace simulator" animation plays onscreen as you adjust the sound.

**LFO1 (Left PAD)**

This PAD adjusts the LFO1 RATE and AMPLITUDE of a preset.
* Horizontal movement (left-right, or X-coordinate) controls the LFO1 RATE from a very slow 8 bar cycle (left) to a very fast 1/64 note triplet cycle (right).
* Vertical movement (up-down, or Y-coordinate) controls the LFO1 AMPLITUDE from 0% (bottom) to 100% (top), controlling the mix level of the modulation.

**FILTER (Right PAD)**

This PAD adjusts the FILTER RESONANCE and CUTOFF of of a preset.
 
<a id="dev"></a>**EASTER EGG** (Dev) **PANEL:**

Parameters (saved with presets):

The 3 compressors are 

1) reverb input compressor, 
2) compressor on 100% wet reverb output before mixing, 
3) the final final master compressor (default settings are more like a limiter).  

We've carefully set the defaults to minimize distortion and provide a baseline loudness...note that all the sound designers who created the bundled presets used these default settings.  Users can change these but it can be a rabbit hole.

DelFCut: We have a low-pass butterworth filter on the delay input that tracks the oscillator filter cutoff.  It defaults to 0.75.  If your oscillator cutoff is 10_000HZ the delay input cutoff will be 7_500HZ.  This way the input to the delay will always have a lower cutoff frequency than the oscillator's cutoff frequency.  It gives a beautiful separation between the oscillators and delay.

DelFRes: Doesn't have an effect because we currently have the resonance of the delay input filter set to 0.

PreGain is the gain on the input to the final master compressor.

DSPParamHalftime: Almost all dsp parameters are "smoothed" to reduce artifacts when switching presets, or zippering when consuming UI events.  You can make this a fast or sllloooooowwww smooth with this parameter.

Settings (stored in settings, not saved with presets):

LockArpRate: OFF by default.  When enabled: loading a preset will ignore the preset's tempo.  This is great for when you want to jam at a constant tempo and blaze through presets.  When we add tempo sync (i.e., Ableton Link) we might have to change how this works.

LockReverb: OFF by default: When enabled: Loading a preset will ignore the preset's reverb settings.  I like to use this when I want to record a dry signal.

LockDelay: OFF by default: When enabled: Loading a preset will ignore the preset's delay settings.﻿