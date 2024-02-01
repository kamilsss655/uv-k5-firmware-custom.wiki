<img align="right" width="155" src="https://github.com/kamilsss655/uv-k5-firmware-custom/assets/148579604/acebb5db-6f3a-4696-825c-f45865bdb998">

_**Disclaimer**_: This is all a hobby. Also maintaining and updating the Wiki.

<br>

On this page you can see how up to date the wiki is.

### The Wiki is _up to date_ until release **[NUNU v.20](https://github.com/kamilsss655/uv-k5-firmware-custom/releases)** :+1:

** **More info will be added when time to do it ;-)** **

<br>

### Changes: [release v.20.2](https://github.com/kamilsss655/uv-k5-firmware-custom/releases) 

DONE: `RP STE` menu item removed (undocumented functionality that didn't work anyway) - 

### Changes: [release v.20.1](https://github.com/kamilsss655/uv-k5-firmware-custom/releases) 

**Features:**
* spectrum attenuate, blacklist, normalize functions are now available in
   * channel mode
   * frequency mode
   * scan range mode
* there were a lot of confusion even for me with the different keybindings across different spectrum modes, so now key bindings are unified across all spectrum modes:
   * `KEY FN1` blacklist
   * `KEY FN2` attenuate
   * `KEY 2` normalize
   * `KEY` 8 toggle backlight
* attenuate usage has been simplified so now it can be applied anytime to current peak bar
* spectrum attenuate, blacklist, normalize modifiers reset if we switch spectrum modes

**Changes**
* spectrum attenuate function doesn't work when there are more than 128x samples, so it cannot be activated in such case to prevent errors
   * When a spectrum scan has more than 128x samples, the spectrum _attenuate_ function cannot be activated
* spectrum frequency **_change step adjustment_** with `KEY 2` and `KEY 8` _has been removed_ and **is now always auto-adjusted** to _half a spectrum bandwidth_, and its **display have been replaced** with status indicators for _**blacklist **_and _**attenuate functions**_

**Fixes:**
* fixed messenger to work reliably with all the channel bandwidths
   * deviations for all the channel bandwidths have been calibrated
   * So no need to set 25Khz / can be removed
* 🎉 fix [#106](https://github.com/kamilsss655/uv-k5-firmware-custom/issues/106) by a new developer **@T1MOXA** who found the bug and submitted the first contributor pull request for this project 🎉

<br>

### Changes: [release v.xy.z](https://github.com/kamilsss655/uv-k5-firmware-custom/releases) 

Parts from the release notes that are still being updated in this online manual/Wiki, are mentioned here ...

* none