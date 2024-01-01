# Spectrum Sweep screen

<br> 
## Additions

**The spectrum functionality has changed** and can now _also be started from Memory channel mode_.

some mods introduced by me:

ENABLE_SPECTRUM_COPY_VFO allowing to exit the spectrum and fine tuning screen with PTT button and copy current peak frequency, modulation, step, bandwidth to VFO. Also entering spectrum will carry these settings from VFO (full integration). Now to enter fine tuning screen in spectrum press MENU button. This allows you to save and respond to the frequencies found much faster.

ENABLE_SPECTRUM_SHOW_CHANNEL_NAME shows channel number and channel name of the peak frequency in spectrum

ENABLE_SPECTRUM_CHANNEL_SCAN this enables spectrum channel scan mode (enter by going into memory mode and press F+5, this allows SUPER fast channel scanning (4.5x faster than regular scanning), regular scan of 200 memory channels takes roughly 18 seconds, spectrum memory scan takes roughly 4 seconds, if you have less channels stored i.e 50 - the spectrum memory scan will take only 1 second
VOXSen fixed and improved VOX sensitivity setting from menu. Added VoxDel - VOX delay setting allowing to set value to 0 for no VOX delay which might be useful for packet radio enthusiasts (APRS etc.).

### Keyboard shortcuts
In VFO mode long press 5 to enter scan range mode
In VFO mode long press 5 then press F+5 to enter spectrum scan range mode
In Memory Channel mode press F+5 to enter SUPER FAST spectrum channel mode
Press F+5 to enter spectrum mode
While in spectrum mode press MENU to enter fine tuning mode
While in spectrum mode or fine tuning mode short press PTT to copy current modulation, step, frequency, bw and enter VFO mode
While in spectrum channel mode press 4 to toggle scan lists.

## Regular instructions

<br> 

Press `F` + `5 NOAA` to turn on the **Spectrum analyzer**. 

The current VFO/Memory frequency will be the _**center frequency**_ of the spectrum sweep

<img width="300" src="https://github.com/egzumer/uv-k5-firmware-custom/assets/148579604/80dfe424-f5d4-432b-9b95-32d116db9bd9">
<br> 

Spectrum analyzer can also be used with [ScnRng mode](https://github.com/kamilsss655/uv-k5-firmware-custom/wiki/10-%E2%80%90-Radio-operation#scan-frequency-range-function) _**??? change hyperlink**_

> NOTE: in this mode blacklist is limited to 15 frequencies **??? check value 15/200 ???**

##  Button functions
* `1` / `7` - increases/decreases frequency step between consecutive bars
* `4` - 
  * From _VFO-mode_: toggles the number of bars (channels) in the graph 
  * From _Memory-channel-mode_: selects scanlist **SL I**, **SL 2**, **All** selectable by user. This can be actually useful to have different scan lists for different modulations, as spectrum channel scan uses single modulation for the whole scan 
* `2` / `8` - increases/decreases frequency step size by which the graph is scrolled with `UP/DOWN` buttons
* `5` - shows a frequency input box for lower sweep frequency (value in **MHz**, `*` - decimal point)
* `3` / `9` - increase/decrease maximum dB value (vertical scale)
* `6` - toggles receiver bandwidth
* `*` / `F` - increase/decreases squelch level
* `0` - toggles modulation type (FM/AM/USB)
* `Side Button I` - excludes current frequency in the spectrum scan (add to blacklist)
* `Side Button II` - toggles backlight
* `UP` and `DOWN` keys in spectrum channel mode now resets the exclude frequencylist (blacklist)
* `EXIT` - exits to the previous screen/function
* `PTT` - will put radio into **channel memory mode** with the corresponding peak channel
<br> 

# Detail Monitor screen

<img width="300" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/99c85a3d-bfee-4998-a3ea-f2e4dc59a391">

##  Button functions
* `M` - Scrolls through the parameters displayed at the bottom of the screen which can be adjusted with `UP/DOWN`
  * LNA$ - Short Low Noise Amplifier $
  * LNA - Low Noise Amplifier
  * PGA - Programmable Gain Amplifier
  * IF - Intermediate Frequency

* `EXIT` - exits to the previous screen of the spectrum analyzer
<br> 

# Documentation
* Instruction for the Spectrum Analyzer (_initial version_) [QuanSheng.UV.K5.Spectrum.analyzer.guide.EN.pdf](https://github.com/kamilsss655/uv-k5-firmware-custom/files/13802044/QuanSheng.UV.K5.Spectrum.analyzer.guide.EN.pdf)
<br> 

# Note 
* When spectrum analyzer is active, you cannot communicate with Chirp. **???**


