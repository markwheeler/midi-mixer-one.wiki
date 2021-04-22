MIDI Mixer One operates as a standard USB MIDI controller with knobs sending Control Change values and keys sending note on/off messages.

By default, key 1 sends all the current knob values (and no note message) to get the receiver in sync with the controller.

[[DIY Guide|DIY]]

## Configuration

Use the [web configuration tool](https://www.markeats.com/controller-config/) to adjust MIDI channels, CCs, etc.
You'll need a browser that supports WebMIDI (eg, Chrome).

<a href="https://www.markeats.com/controller-config/">
<img alt="Web config screenshot" src="https://github.com/markwheeler/midi-mixer-one/blob/main/images/web-config-01.png" width="707">
</a>

## Updating the Firmware

You can check the firmware version in the web configuration tool. To update:

1. Connect the controller to your computer.
2. Download the [latest release](https://github.com/markwheeler/midi-mixer-one/releases) hex file.
3. Download [Teensy Loader](https://www.pjrc.com/teensy/loader.html), open the hex file with it and make sure Auto is enabled.
4. Push down (no need to hold) the small white button inside the controller, next to the orange LED. The corner of a plastic credit card works well here. Don't use anything metal.
5. The LED will turn off momentarily and Teensy Loader will display a brief message. That's it!

## Ableton Live Remote Script
This is fairly specific to my own workflow but included as a basis for customization. The script only maps the keys, leaving the knobs to be assigned using standard MIDI mapping.

[How to install remote scripts](https://help.ableton.com/hc/en-us/articles/209072009-Installing-third-party-remote-scripts).


![MIDI Mixer One photo](https://github.com/markwheeler/midi-mixer-one/blob/main/images/midi-mixer-one-01.jpg)
