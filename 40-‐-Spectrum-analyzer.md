RAW text ???

## Spectrum channel scan
* `4` selects **scanlist 1, 2, all** selectable by user. This can be actually useful to have different scan lists for different modulations, as spectrum channel scan uses single modulation for the whole scan 
* pressing `PTT` button will now put radio into **channel memory mode** with the corresponding peak channel

* `UP` and `DOWN` keys in spectrum channel mode now reset the blacklist

**********************************

# Spectrum Sweep screen
Press `F` + `5 NOAA` to turn on the **Spectrum analyzer**. 

The current VFO/Memory frequency will be the _**center frequency**_ of the spectrum sweep

<img width="300" src="https://github.com/egzumer/uv-k5-firmware-custom/assets/148579604/80dfe424-f5d4-432b-9b95-32d116db9bd9">
<br> 

Spectrum analyzer can also be used with [ScnRng mode](https://github.com/kamilsss655/uv-k5-firmware-custom/wiki/10-%E2%80%90-Radio-operation#scan-frequency-range-function) _**??? change hyperlink**_

NOTE: in this mode blacklist is limited to 15 frequencies 

##  Button functions
* `1` / `7` - increases/decreases frequency step between consecutive bars
* `4` - 
  * From VFO-mode: toggles the number of bars (channels) in the graph 
  * From Memory-channel-mode: selects **scanlist **SL I**, **SL 2**, **All**** selectable by user. This can be actually useful to have different scan lists for different modulations, as spectrum channel scan uses single modulation for the whole scan 
* `UP` and `DOWN` keys in spectrum channel mode now resets the exclude frequencylist (blacklist)
* `2` / `8` - increases/decreases frequency step size by which the graph is scrolled with `UP/DOWN` buttons
* `5` - shows a frequency input box for lower sweep frequency (value in **MHz**, `*` - decimal point)
* `3` / `9` - increase/decrease maximum dB value (vertical scale)
* `6` - toggles receiver bandwidth
* `*` / `F` - increase/decreases squelch level
* `0` - toggles modulation type (FM/AM/USB)
* `Side Button I` - excludes current frequency in the spectrum scan (add to blacklist)
* `Side Button II` - toggles backlight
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


