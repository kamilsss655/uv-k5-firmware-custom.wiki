## Added

### Spectrum-analyzer 
* Can also be started from Memory Channel mode.
* Screen differs in **channel mode** and in **frequency mode** 
* Displays _recognizes received memory channels_ op _top of screen_.
* Switch active Scanlist with `4` and is presented with letters _`SL I`, `SL II`, or `ALL`_ (left on screen, row 3)

> Note: When spectrum analyzer is active, you cannot communicate with Chirp.

### Adjustable VOX-delay to use for Digital communication
`VOX` is split up in 2 menu-items 

57. is renamed VOX menu setting to `VOXSen` (VOX sensitivity) to better indicate intent
10 value is max sensitivity, 1 is min sensitivity, OFF for off
1. new `VOXDel` (VOX delay) menu setting allows to set VOX delay in the range of 0-10 (in increments of 128ms)
0 value is no VOX delay which might be useful for packet radio enthusiasts (APRS etc.)

> * The original VOX-delay was 1280
> * The new (default) value is 4 (x128= 4*128= 512ms)

### `RxOffs` added to use with **Upconverter** 

8. `RxOffs` - receiver frequency offset value. Used for external [Upconverter](https://en.wikipedia.org/wiki/Block_upconverter#:~:text=A%20block%20upconverter%20(BUC)%20is,u%20band%20or%20C%20band.)

  * Is this correct URL ???
  * Perhabs add some text to explain how2use ???

## Modified 
### Power level LOW

Decrease of the LOW value

 Freq | L | M | H
 -- | -- | -- | --
 145 | 0,45 | 3 | 4,6
 430 | 0,3 | 3 | 3,4

Measured on a UVK5(8) with an SX-600 


## Removed 

### DTMF (menu 45- 54)

45. `ANI ID` - DTMF communication radio ID
1. `UPCode` - DTMF code that is sent at the beginning of transmission
1. `DWCode` - DTMF code that is sent at the end of a transmission
1. `PTT ID` - sets if `UPCode` and/or `DWCode` should be transmitted
1. `D ST` - DTMF side tone switch, lets you hear transmitted tones in the radio speaker
1. `D Resp` - DTMF decoding response 
   * DO NOTHING: do nothing
   * RING - Local ringing
   * REPLY - reply response
   * BOTH - local ringing + reply response
1. `D Hold` - DTMF auto reset time
1. `D Prel` - DTMF pre-load time
1. `D Decd` - enables DTMF decoder
1. `D List` - list of DTMF constacts

Note:
   * DTMF will _not be supported_ due to limited space.
   * Send DTMF-tones from keyboard are supported.

