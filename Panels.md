AudioKit Synth One has six edit panels which allow you to alter parameters which control the sound characteristics of each sound preset. This section provides a high level overview of each panel, and then detailed information about each parameter or control in a panel.

<a id="main"></a>
## Main Panel

This panel contains some of the most commonly used elements of Synth One. These could also be referred to as the "Performance Characteristics" of a Synth One Preset. When playing Synth One, these controls can radically effect the overall character of the sound Preset being used. For example, adjusting the Frequency Dial (which is also often modified by the MOD slider), often modifies a sound between a high frequency/tinny/sharp sound, to a fatter/rounder/bass-like one.

![AKSO Section: Main](images/mainPanel.jpg)

***

**Oscillators 1 & 2**

<img src="images/dco1.png" height="300">

The **Waveform Type** slider zone of each DCO is not simply 4 wavetable shapes (triangle, wide square, thin square, and saw) to select from, rather it's a dynamic polymorphic waveform slider that allows subtle modification between the available wave shapes. As you move horizontally across the shapes, you can hear the delicate differences between them as they blend smoothly together.

**DCO 1** _(Digitally Controlled Oscillator No. 1)_
* **Waveform Type** (Triangle, Wide Square, Thin Square, Saw): Controls waveform shape/timbre/character.
* **Semitones control dial**: Controls note value between -12 and +24 semitones.
 
<img src="images/dco2.png" height="300">

**DCO 2** _(Digitally Controlled Oscillator No. 2)_
* **Waveform Type** (Triangle, Wide Square, Thin Square, Saw): Controls waveform shape/timbre/character.
* **Semitones control dial**: Controls note value between -12 and +24 semitones.
* **Detune control dial**: Controls the note detune value between -4.00 and +4.00 Hz. This allows DCO 2 to shift softly in pitch which can create everything from pleasing accidental notes, or wildly disturbing shifts in tonal cadence. Perfect for everything from Jazz to Horror Soundtrack music!

***

**Master Volume** control dial: Controls the main output level of the current Preset

Slide up ⬆️ to increase the level of the Preset, up to 200% — Which is 100% louder than most other synthesizers available on the market today.

Slide down ⬇️ to decrease the overall level of the Preset, down to 0% — Completely silent, not sure why you would ever need to do this however, feature was clearly included for completeness.

***

**Waveform Animation Window**: Displays an animated waveform of the note(s) being played. Tap on the window to switch between Line and Fill rendering modes.

***

**Filter**

Use filters to restrict frequency ranges in presets, similar to using EQ to control specific audio spectrum frequencies to reduce/boost bass, mid, or treble frequencies. In this case, with far more precise control. 

**Type**

* **Low Pass**: This filter type is typically used for fatter, warmer analog-type sounds. Sound frequencies below Frequency cutoff value are allowed to 'pass-through" and frequencies above the cutoff are rejected. 
* **Band Pass**:  This focused filter is typically used to create sounds that sit squarely in fairly specific sonic spectrum ranges, typically used more for special effects than anything else. Band Pass allows a range of frequencies within (⚠️ ±64 Hz) of the Frequency Cutoff value to pass through while stopping all frequencies above and below this amount.

* **High Pass**: This filter type is typically used from brighter, thinner digital-like sounds. Sound frequencies above Frequency cutoff value are allowed to 'pass-through" and frequencies below the cutoff are rejected. 

**Frequency** dial control: This dial controls the Filter value from 64 Hz to 22050 Hz

**Resonance** dial control: Controls emphasis added through feedback at the cutoff frequency. This often adds a phase-shift effect in presets. 

***

**Glide** control dial: Controls the amount of "glide" (Legato) between notes. This is most noticeable when the Mono and Legato control switches are activated.

***

**Mono** toggle switch: This on/off control switches between monophonic (single-note) and polyphonic (multiple notes) modes. Typically mono is used for solo/arpeggiated/sequenced sounds where only one note is played at any given moment. When mono is off, multiple, polyphonic notes and chords are the order of the day.

**Legato** toggle switch: This on/off switch controls the smoothness of transition between one note and another. When Legato is on and Glide is high, notes will sound like the are "bending" into each other smoothly rather than abruptly. This can be used to simulate a finger slide of a traditional stringed instrument, or even  otherworldy like a theremin.

***

**Sub** (Ocsillator)

This oscillator allows you to control sub-frequency amplification which can add a subtle controlled distortion elements to your overall sound. 
* **Amp** control dial : The amplification amount which is applied to the Preset. The 
* **-24** toggle switch: When on, this toggle lowers the sub frequencies 24 semitones (2 octaves).
* **Square**  toggle switch: When activated, this introduces an additional square wave to the sound, often introducing additional high frequency brightness to the tone. 

***

**Volume**
* **DCO1**: Controls the overall volume of oscillator 1.
* **DCO2**: Controls the overall volume of oscillator 2.

***

**Mix**
* **DCO 1-2**: Controls the mix ratio between Volume DCO1 and DCO 2

***

**FM** (Oscillator)

This FM oscillator implements what is commonly known as a "classic FM oscillator pair," with one carrier oscillator and one modulator oscillator.

* **Amp:** control dial: Controls the overall level of the FM Oscillator. 
* **Mod:** control dial: From a sound designer point of view, Modulation index can often be seen as a sort of brightness control. This is an oversimplification, but it may be helpful to think of it that way.

**Behind The Scenes:**

> _ƒ ( t ) = a ( t ) sin (2 π ƒ<sub>c</sub> t + i ( t ) sin ( 2 π ƒ<sub>m</sub> t ) )_

![The FM Modulation Index Equation](https://i.imgur.com/wf0Ywl2.png)

***

**Noise**
 
* **Amp**: Increases/Decreases the amount of (⚠️ white?) noise added to the current Preset.

***

**Global**
* **Widen**: Acoustically spreads the stereo effect of the current performance Preset.
* **Arp/Seq**: On/off control for the note sequencer/arpeggiator.
* **BPM** (Beats Per Minute): Current tempo for the sequence/arpeggiator. Tap to enter a value, or slide your finger up/down to increase/decrease BPM. ⚠️ _(Feature Request: tap repeatedly to set tempo)_
* ▲ **Up Arrow**: Speeds the tempo of the sequencer/arpeggiator up.
* ▼ **Down Arrow**: Slows the tempo of the sequencer/arpeggiator down.

***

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
 
<a id="haq"></a>
## Hacker Panel:

This hidden Dev/Easter Egg panel was discovered in a matter of days after initial release, and though it's got a bunch of knobs to fiddle with we recommend using it with caution since it's main purpose was to tweak settings and balance sound levels out for our presets. In some ways this panel could be called the Advanced Settings panel, though it feels more like an Easter Egg. Many settings in this panel are saved with the other Preset panel settings, so once you commit to a change, it will stick. Some settings are Global Overrides and change **every Preset** globally, so **be careful** using those especially.

**Compressors**:

1. Reverb Input Compressor
1. Compressor on 100% wet reverb output before mixing 
1. Master Compressor (default settings are more like a limiter).

We've carefully set the defaults to minimize distortion and provide a baseline loudness… note that all the sound designers who created the bundled presets used these default settings. Users can change these but it can be a rabbit hole.

**DelFCut**:

We have a low-pass Butterworth filter on the delay input that tracks the oscillator filter cutoff. It defaults to 0.75. If your oscillator cutoff is 10,000HZ the delay input cutoff will be 7,500HZ. This way the input to the delay will always have a lower cutoff frequency than the oscillator's cutoff frequency. It gives a beautiful separation between the oscillators and delay.

**DelFRes**:

Doesn't have an effect because we currently have the resonance of the delay input filter set to 0. This setting is reserved for future potential (ab)use.

**PreGain:**

The input gain for the Master Compressor.

**DSPParamHalftime:**

Almost all DSP parameters are "smoothed" to reduce artifacts when switching presets, or zippering when consuming UI events. You can make this a fast or sloooooow smooth with this parameter.

**Settings** (Not saved with Presets):

These are a few variables that we wanted to set apart from the Preset saves in order to control a few Global Parameters and not have to fiddle around while scrubbing through Presets. Can be useful when you're trying to find a certain sound that you need to have Arp/Warble at a particular tempo, or with a specific Reverb/Delay combo. Flip these switches back off when you want the Preset to override these Settings.

**LockArpRate:**

OFF by default. When enabled: loading a Preset will ignore the Preset's tempo. This is great for when you want to jam at a constant tempo and blaze through Presets. When we add tempo sync (i.e., Ableton Link) we might have to change how this works.

**LockReverb:**

OFF by default. When enabled: Loading a Preset will ignore the Preset's Reverb settings. We like to use this when we want to record a dry signal across multiple Presets. Useful for adding effects in your DAW, post-recording.

**LockDelay:**

OFF by default. When enabled: Loading a Preset will ignore the Preset's Delay settings.﻿ Again, useful for applying delay in you DAW, after you've recorded Synth One.