<img align="right" width="155" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/acebb5db-6f3a-4696-825c-f45865bdb998">

_**Disclaimer**_: This is all a hobby. Also maintaining and updating the Wiki.

<br>

On this page you can see how up to date the wiki is.

### The Wiki is _up to date_ until release **[NUNU v.19.7](https://github.com/kamilsss655/uv-k5-firmware-custom/releases)** :+1:

** **More info will be added when time to do it ;-)** **
<br>

### Changes: [release v.19.8](https://github.com/kamilsss655/uv-k5-firmware-custom/releases) 

Parts from the release notes that are still being updated in this online manual/Wiki, are mentioned here ...

**Features**
* ✨✨ new spectrum channel mode attenuate function ✨✨
   * sometimes there is a channel that has some interference, opening squelch randomly etc., before we had to either blacklist such channel or move the squelch threshold line higher, with this feature we can just attenuate particular channel
   * in order to use it press `F2` when RX is on, it will apply attenuation to the currently listened channel
* ✨✨ new spectrum channel mode indicators ✨✨
   * `BL` - blacklist applied indicator
   * `ATT` - attenuation applied indicator
   * `N(0x)` - normalization function applied indicator
* screen auto-adjusts after normalization function has been applied

**Changes**
* key assignment changes in spectrum channel mode:
   * `KEY 2` normalization function toggle
   * `KEY 8` backlight toggle

**Fixes**
* fixed normalize function toggle to work more reliably (previous release fix)

*********

### Changes: [release v.19.9](https://github.com/kamilsss655/uv-k5-firmware-custom/releases) 

**Fixes**
* fix AM audio clipping in spectrum bug introduced in v.19.4
the sticky squelch solution was resetting the AGC during RX, so the audio was overloaded each time the AGC was reset
* [https://github.com/kamilsss655/uv-k5-firmware-custom/issues/76](https://github.com/kamilsss655/uv-k5-firmware-custom/issues/76) - remove beep on startup option
* add slight delay to spectrum RSSI read during active RX to save battery life
* charging indicator turned off, as it doesn't work anyway

### Changes: [release v.xy.z](https://github.com/kamilsss655/uv-k5-firmware-custom/releases) 

Parts from the release notes that are still being updated in this online manual/Wiki, are mentioned here ...

* none