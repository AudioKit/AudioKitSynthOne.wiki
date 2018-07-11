AudioKit Synth One has six edit panels which allow you to alter parameters which control the sound characteristics of each sound preset. This section provides a high level overview of each panel, and then detailed information about each parameter or control in a panel.

<a id="main"></a>
## Main (Oscillator) Panel

This panel contains some of the most commonly used elements of Synth One. These could also be referred to as the "Performance Characteristics" of a Synth One Preset. When playing Synth One, these controls can radically effect the overall character of the sound Preset being used. For example, adjusting the Frequency Dial (which is also often modified by the MOD slider), often modifies a sound between a high frequency/tinny/sharp sound, to a fatter/rounder/bass-like one.

![AKSO Section: Main](images/mainPanel.jpg)

<img src="images/dco1.png" height="300">

**DCO 1** _(Digitally Controlled Oscillator No. 1)_
* **Waveform Type** (Sine, Square, Square 2, Saw): Controls waveform shape/timbre/character.
* **Semitones control dial**: Controls note value between -12 and +24 semitones.

The **Waveform Type** zone of each DCO is not simply 4 wavetable shapes to select from, rather it's a dynamic polymorphic waveform slider that allows subtle modification between the available shapes. As you move  horizontally across the shapers, you can hear the delicate differences between them as they blend smoothly together.
 
<img src="images/dco2.png" height="300">

**DCO 2** _(Digitally Controlled Oscillator No. 2)_
* **Waveform Type** (Sine, Square, Square 2, Saw): Controls waveform shape/timbre/character.
* **Semitones control dial**: Controls note value between -12 and +24 semitones.
* **Detune control dial**: Controls the note detune value between -4.00 and +4.00Hz. This allows DCO 2 to shift softly in pitch which can create everything from pleasing accidental notes, or wildly disturbing shifts in tonal cadence. Perfect for everything from Jazz to Horror Soundtrack music!

[**Master Volume**](#master_volume) control dial: Controls the main output level of the current performance Preset.

**Waveform Animation Window**: Displays an animated waveform of the note(s) being triggered.

**Filter**
* Type (Low Pass, High Pass, Band Pass)
* Frequency
* Resonance

**Glide** control dial: Controls the amount of "glide" (Legato) between notes. This is most noticeable when the Mono and Legato control switches are activated.

**Mono** control switch: This on/off control switches between monophonic (single-note) and polyphonic (multiple notes) modes. Typically mono is used for solo/arpeggiated/sequenced sounds where only one note is played at any given moment. When mono is off, multiple, polyphonic notes and chords are the order of the day.

**Legato** control switch: This on/off switch controls the smoothness of transition between one note and another. When Legato is on and Glide is high, notes will sound like the are "bending" into each other smoothly rather than abruptly. This can be used to simulate a finger slide of a traditional stringed instrument, or even  otherworldy like a theremin.

**Sub**
* Amp
* -24
* Square

**Volume**
* DCO1
* DCO2

**Mix**
* DCO 1-2

**FM**
* Amp
* Mod

**Noise**
* Amp

**Global**
* **Widen**: Acoustically spreads the stereo effect of the current performance Preset.
* **Arp/Seq**: On/off control for the note sequencer/arpeggiator.
* **BPM** (Beats Per Minute): Current tempo for the sequence/arpeggiator (tap on the box to set tempo?)
* **Down Arrow**: Slows the tempo of the sequencer/arpeggiator down.
* **Up Arrow**: Speeds the tempo of the sequencer/arpeggiator up.


--
<a id="master_volume"></a>
## Master Volume
![AKSO Master Level](images/masterVolume.jpg)

This knob controls the master volume of a Preset.

Slide up ⬆️ to increase the level (loudness) of a Preset.

Slide down ⬇️ to decrease the level (loudness) of a Preset.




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
 
<a id="dev"></a>
## DEV (Hidden) PANEL:

This hidden panel was discovered pretty quickly by a few of our early adopters, and though it's got a bunch of knobs to fiddle with we recommend using it with caution since it's main purpose was to tweak settings and balance sound levels out for our presets. In some ways this panel could be called the Advanced Settings panel, though it feels more like an Easter Egg. All the settings in this panel are saved with the other Preset panel settings, so once you commit to a change, it will stick. 
  
**Parameters:**

The 3 Compressors are: 

1. Reverb Input Compressor
1. Compressor on 100% wet reverb output before mixing 
1. Master Compressor (default settings are more like a limiter).  

We've carefully set the defaults to minimize distortion and provide a baseline loudness… note that all the sound designers who created the bundled presets used these default settings. Users can change these but it can be a rabbit hole.

**DelFCut**:

We have a low-pass butterworth filter on the delay input that tracks the oscillator filter cutoff.  It defaults to 0.75.  If your oscillator cutoff is 10_000HZ the delay input cutoff will be 7_500HZ.  This way the input to the delay will always have a lower cutoff frequency than the oscillator's cutoff frequency.  It gives a beautiful separation between the oscillators and delay.

**DelFRes**:

Doesn't have an effect because we currently have the resonance of the delay input filter set to 0.

**PreGain:**

The gain on the input to the final master compressor.

**DSPParamHalftime:**

Almost all dsp parameters are "smoothed" to reduce artifacts when switching presets, or zippering when consuming UI events.  You can make this a fast or sllloooooowwww smooth with this parameter.

**Settings** (Not saved with Presets):

These are a few variables that we wanted to set apart from the Preset saves in order to control a few Global Parameters and not have to fiddle around with across Presets. Can be useful when you're trying to find a certain sound that you need to have at a certain tempo, or with a Particular Reverb/Delay combo. Flip these switches off when you want the Preset to override these global overrides.

**LockArpRate:**

OFF by default.  When enabled: loading a preset will ignore the preset's tempo. This is great for when you want to jam at a constant tempo and blaze through presets. When we add tempo sync (i.e., Ableton Link) we might have to change how this works.

**LockReverb:**

OFF by default. When enabled: Loading a preset will ignore the preset's reverb settings.  We like to use this when we want to record a dry signal.

**LockDelay:**

OFF by default. When enabled: Loading a preset will ignore the preset's delay settings.﻿


--

PAGE NOTES:
* Typically sounds on a synth are referred to as a "Preset" in AKS1 they are called "Preset" - May need to check the text for occurrences of 'Preset/Presetes/etc' and replace with 'preset/presets/etc'
* This section details all the functions available in Synth One, firstly by providing an overview of each section, and then drilling down to each individual feature, providing as much detail as possible.