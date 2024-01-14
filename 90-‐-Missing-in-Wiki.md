<img align="right" width="155" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/acebb5db-6f3a-4696-825c-f45865bdb998">

_**Disclaimer**_: This is all a hobby. Also maintaining and updating the Wiki.

** **More info will be added when time to do it ;-)** **

On this page you can see how up to date the wiki is.

<br>

### The Wiki is _up to date_ until release **NUNU v.19** :+1:

On this page is a checklist of new/changed items that have to be edited in the Wiki

Check the [description per release](https://github.com/kamilsss655/uv-k5-firmware-custom/releases) to see if there is an update that has not yet been processed.
That content is then copied below, to be processed in the Wiki.

<br>

#### Changes: [release v.18](https://github.com/kamilsss655/uv-k5-firmware-custom/releases) 

* Some more info on How2Use the _**new Messenger Feature**_ will be updated in this online manual/Wiki

   `F+MENU`activates Messenger (thanks to great work of @joaquimorg)

Keys :

<img align="right" width="355" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/55d021c0-c065-495d-80a6-65d591efafd4">

* "*" - Change keyboard, Upper case, Lower case, Numeric.
* "0" - Space, except in numeric mode.
* "F" - Backspace
* "(Long press) F" - Clear all messages
* "UP" - Recalls last sent message
* "M" - Transmits message in the frequency of active VFO.
* "Exit" - Close application

<br>

#### Changes: [release v.19](https://github.com/kamilsss655/uv-k5-firmware-custom/releases) 

**FM radio is back**
* it has been completely rewritten to be _**micro size**_. So there's more space for other fun 👍 
* all the tuning procedures are now handled by the FM chip etc.
* it has been simplified so the only buttons needed to operate are KEY_UP and KEY_DOWN to tune channels
* frequency range and channel spacing have been restored to default USA/Europe settings which may result in improved reception in these regions

**known bugs**
  * dual watch is not working while the radio is on, only primary channel interrupts the radio (this was present in previous implementation as well)
  * sometimes radio skips valid frequency, this is due to the fact that now the FM radio chip determines whether the frequency is valid or not, this is not something that can be controlled in firmware now

<br>

#### Changes: [release v.19.1](https://github.com/kamilsss655/uv-k5-firmware-custom/releases) 

🔴 WARNING: Please make a backup of your EEPROM before flashing this release. 🔴

It will not damage your calibration data, but it might erase your stored channels and settings.

**Features**
* new 48.`Passwd`- menu setting: (`sql`is now 49)
  * allows to set POWER ON PASSWORD from the menu
  * enter PIN with digits on the keyboard and press `MENU` to confirm
  * to disable the `Passwd` setting use `KEY_UP` or `KEY_DOWN` and press `MENU` to confirm
_**after 3 wrong PIN entries the device will perform a factory reset, erasing all the stored channels and settings**_

**Fixes**
* ChSave menu option now selects current channel in order to update it
* FM radio was tuned to the wrong frequency after reboot
<br>

#### Changes: [release v.xy.z](https://github.com/kamilsss655/uv-k5-firmware-custom/releases) 

Parts from the release notes that are still being updated in this online manual/Wiki, are mentioned here ...

* none.