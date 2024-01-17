## Disclaimer

This is a hobby project. A fun and voluntary job to create beautiful functionality with the radio. 
The functionality is created with software (firmware) that controls hardware components.

These are the ideas and insights from this development project and they are shared so that not only we but also you can enjoy the possibilities that arise.

_** Thanks you for the positive responses, ideas and participation **_ 

Not all wishes are feasible or suitable for this project because there is always the limit of 60Kb in which everything must fit.
There are several firmware projects with different choices and functionality for this radio.

That also means that everything is not right the first time.
And the sources, documentation, etc. have limitations. 
The radio also has limitations (that's why it costs so little), but with creativity you can create a lot of beautiful things.
Sometimes things cannot be better, or it is not yet clear how things can be done differently.

_**We ENJOY and SHARE this hobby**_

## Tips 

### What if Spectrum Scan Freezes.

This is caused by a strong signal. The only way to fix this is to lower your gain settings in spectrum (_while antenna is disconnected_).

   * _Disconnect the antenna_ and check if the freezing will stop.
   * Press `M` twice
   * Then reduce the LNA$ and/or LNA parameter.
   * _Connect the antenna_ again and see if the value can be slightly higher.

### Detect the tail tone of other radio with `CTCSS` scanner
   * the `CTCSS` scanner can be used to detect the tail tone other radios are using (it might take a while and take multiple transmissions as the tail transmission is very short)
      * once found set the `SqTone` to found value and enjoy no squelch sound 😄
* `SqTone` sets the squelch tail tone used for RX/TX when no DCS/CTCSS is used to make radio compatible with more expensive radios
   * default value is `55Hz` - compatible with other Quansheng and Baofeng radios
* when CTCSS is used `180* phase shift` tail is enabled for RX/TX to be compatible with more expensive radios

> [!NOTE]
> _tail tones below 65Hz are not reliably detected by the CTCSS scanner - likely by the design of the chip and to be fair these are not standard CTCSS tones. they work perfectly when used as SqTone or TxCTCSS/RxCTCSS though_
>

### Menu - Recommended settings 

Numbering of menu-items is based on _release 19.1_

   * 1 `Step` - step of the frequency. Set this to **12.50** kHz
   * 2 `Bandw`- bandwidth. Set this to **12.50** kHz
   * 14 `Demodu` - demodulator mode. Put it on **FM.**
   * 30 `Mic` - microphone sensitivity. Set it **+15.1**dB
   * 33 `CHDISP` - Channel display style (name + frequency or number). Set this to Name + Freq
   * 32 `POmMsg` - power on message. Set this to **Message**
   * 33 `BatTxt` - Additional battery value. Set this to **Voltage**
   * 36 `BackkLt` - Backlight duration. Set this to **2 minutes**
   * 47 `RXMode` - Set it to **Main TX Dual RX** - always transmits on the primary channel (marked ►), listens to both.

**And as an option in the [hidden menu](https://github.com/kamilsss655/uv-k5-firmware-custom/wiki/20-%E2%80%90-Menu#hidden-menu)**

   *  56 `BATCAL` - Battery calibration. Measure the battery voltage with a voltmeter (on the metal loops on the back of the radio) and adjust the value in the menu accordingly.

                For my radios this value was 1889 to 1950 and 1896 -> 2021.

   *  57 `Battyp` - battery type. The UVK5 (8) is 1600 mAh and the UV5R-Plus often 2200 mAh.
