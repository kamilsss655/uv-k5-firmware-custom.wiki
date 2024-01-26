Thanks to great work of @joaquimorg, we now have the _**new Messenger Feature**_ 

`F+` `MENU`activates Messenger

**Keys**

<img align="right" width="400" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/55d021c0-c065-495d-80a6-65d591efafd4">

* `*` - Change keyboard, **U**pper case, **L**ower case, **N**umeric.
* `0` - Space, except in numeric mode.
* `F` - Backspace
* Long-press `F` - Clear all messages
* `UP` - Recalls last sent message
* `M` - Transmits message in the frequency of active VFO.
* `Exit` - Close application

<br>

**Note**

<img align="right" width="400" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/6f64ded9-ddf7-468c-8b28-1902ffed2435">

* When the radio is on the correct frequency and a message is received, but messenger not active on screen, you get an `audio notification` and a `envelope`-sign is on the screen.
* The receiving radio does a Conformation - TX with Green-LED (not RED)
* When that conformation is correctly received on the initual radio, an `+`-sign is printed after the transmitted text


# ✨ NEW Encryption ✨

* ✨✨ new ChaCha20 256 bit encryption for the messenger ✨✨
  * allows sending and receiving encrypted messages
  * new `EncKey` menu item
   * for more details please see the [encryption](https://github.com/kamilsss655/uv-k5-firmware-custom/wiki/44-%E2%80%90-Encryption)
  * if you are testing with two radios locally make sure:
    * TX on LOW power
    * **use 25k bandwidth**
    * make sure there is at least 1 meter distance between two devices


The encryption technique is explained in a [separate chapter 44](https://github.com/kamilsss655/uv-k5-firmware-custom/wiki/44-%E2%80%90-Encryption)





