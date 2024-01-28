## Additions: Extra functionality
<br>

<img align="right" width="300" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/1bded9fc-6aa1-4941-a86d-d324b82409e8">

Some mods introduced by me on the spectrum functionality.

* ENABLE_SPECTRUM_CHANNEL_SCAN this enables _**spectrum channel scan mode**_ (enter by going into memory mode and press F+5, this allows **SUPER fast channel scanning** (4.5x faster than regular scanning). 

   Regular scan of 200 memory channels takes roughly 18 seconds, spectrum memory scan takes roughly 4 seconds, if you have less channels stored i.e 50 - the spectrum memory scan will take only 1 second.

* ENABLE_SPECTRUM_SHOW_CHANNEL_NAME shows _channel number_ and _channel name_ of the peak frequency in spectrum

* ENABLE_SPECTRUM_COPY_VFO allowing to exit the spectrum and fine tuning screen with `PTT` and copy current peak frequency, modulation, step, bandwidth to VFO. Also entering spectrum will carry these settings from VFO (full integration). Now to enter fine tuning screen in spectrum press `MENU`. This allows you to save and respond to the frequencies found much faster.

* Green RX LED turns `on` in spectrum only when `BlMax` > 7, to improve user experience in _low light conditions_

* Squelch Tail tone Elimination works in spectrum (if matches settings in menu-`SqTone` )
<img width="300" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/49b7cdb5-fdc0-4a27-b8f6-6816651a4238" align="right" >

* _Attenuate_ function
     * sometimes there is a channel that has some interference, opening squelch randomly etc., before we had to either blacklist such channel or move the squelch threshold line higher, with this feature we can just attenuate particular channel
     * in order to use it press `FN2` when RX is on, it will apply attenuation to the currently listened channel. You'll see a `ATT` indicator at the bottom of the screen. 

* _Mode indicators_ (on bottom center of the screen and top-left)
   * `BL` - blacklist applied indicator
   * `ATT` - attenuation applied indicator
   * `N(0x)` - normalization function applied indicator

* Screen auto-adjusts after _normalization function_ has been applied. `N(0x)` on screen
<img width="625" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/76f3cf46-8ff5-4754-884a-6abe2443c74a" hspace="30" >

### Button functions
* In _Memory Channel mode_ press `F+5` to enter **SUPER FAST** _spectrum channel mode_
* In _VFO-mode_ long press `5` to enter _scan range mode_ (ScnRng on display)
* In _VFO-mode_ long press `5` then press `F+5` to enter _spectrum scan range mode_
* `KEY 2` toggles _spectrum channel mode **normalization function**_, that brings up all of the RSSI readings to the peak value. Resolves the 'valley problem' with channels hiding behind other channels of higher noise floor
  * _**To use it**_, wait until there are _no active TX peaks_ across the whole spectrum and press `KEY 2`
  * _**To turn it off**_ press `KEY 2` again or use the reset blacklist `UP/DOWN` buttons 
* `KEY 3` and `KEY 9` adjusts the scaling of the spectrums y-axis between -130 and 10 dB (default is 50 dB). The value is displayed in the top left part of the screen.
* `KEY 4` toggles scanlist **SL I**, **SL 2**, **All**. This can be actually useful to have different scan lists for different modulations, as spectrum channel scan uses single modulation for the whole scan.
* `KEY 6` toggles the bandwidth between **5**, **6.25**, **8.33**, **12.5** and **25** kHz
* `KEY 8` backlight toggle
* `KEY *` and `KEY F` adjusts the squelch level which is represented by the dotted line.
* `FN1` While **RX is on**, pressing `FN1` will put the current channel on the _BlackList_. You'll see a `BL` indicator at the bottom of the screen. 
* `FN2` While **RX is on**, pressing `FN2` will apply _Attenuation_ to the currently listened channel. You'll see a `ATT` indicator at the bottom of the screen. 

<br>

## Spectrum Sweep screen
<br> 

Press `F`+ `5` to enter the _spectrum mode_ of the **Spectrum analyzer**. 

The current VFO/Memory frequency will be the _**start frequency**_ of the spectrum sweep

<img width="300" src="https://github.com/egzumer/uv-k5-firmware-custom/assets/148579604/80dfe424-f5d4-432b-9b95-32d116db9bd9" hspace="30" >
<br> 

* Spectrum analyzer can also be used with [ScnRng mode](https://github.com/kamilsss655/uv-k5-firmware-custom/wiki/10-%E2%80%90-Radio-operation#scan-frequency-range-function-scnrng) 
> [!NOTE]
> in this mode **Blacklist** is limited to **200** frequencies

###  Button functions
* `1` / `7` - increases/decreases frequency step between consecutive bars
* `4` - 
  * From _VFO-mode_: toggles the number of bars (channels) in the graph. 
  * From _Memory-channel-mode_: toggles scanlist **SL I**, **SL 2**, **All**. 
* `2` / `8` - increases/decreases frequency step size by which the graph is scrolled with `UP/DOWN` buttons
* `5` - shows a frequency input box for lower sweep frequency (value in **MHz**, `*` - decimal point)
* `3` / `9` - increase/decrease maximum dB value (vertical scale)
* `6` - toggles receiver bandwidth
* `*` / `F` - increase/decreases squelch level
* `0` - toggles modulation type (FM/AM/USB)
* `Side Button I` - excludes current frequency in the spectrum scan (add to blacklist)
* `Side Button II` - activates spectrum channel mode normalization function (don't press until _no active TX peaks_ in spectrum)
* `UP` and `DOWN` keys in spectrum channel mode now resets _the exclude frequencylist_ (blacklist) and _normalization function_
* `Menu` to enter fine tuning mode (see Detail Monitor Screen)
* `EXIT` - exits to the previous screen/function
* `PTT` - will copy current modulation, step, frequency, bw and enter _VFO mode_

<br> 

## Detail Monitor screen

<img width="300" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/4a274ea0-1808-471c-b5a8-225c5805627f" hspace="30" >

###  Button functions

<img width="450" align="right" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/654df609-922a-4a3c-9f4d-2114ef03373a" hspace="30" >

`M` - scrolls through the parameters displayed at the bottom of the screen which can be adjusted with `UP/DOWN`

  * LNA$ - Low Noise Amplifier $hort
  * LNA - Low Noise Amplifier
  * PGA - Programmable Gain Amplifier
  * MIX - MIXER Gain

<br>

* `EXIT` - exits to the previous screen of the spectrum analyzer

<br> 

## Documentation
* Instruction for the Spectrum Analyzer (_initial version_) [QuanSheng.UV.K5.Spectrum.analyzer.guide.EN.pdf](https://github.com/kamilsss655/uv-k5-firmware-custom/files/13802044/QuanSheng.UV.K5.Spectrum.analyzer.guide.EN.pdf)
<br> 

## Note 
* When spectrum analyzer is active, you cannot communicate with Chirp

