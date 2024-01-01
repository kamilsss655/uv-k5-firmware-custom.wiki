On this page is a checklist of new/changed items that have to be edited in the Wiki

The Wiki is _up to date_ until release **NUNU v.15**

Check the description per release to see if there is an update that has not yet been processed.
That content is then copied below, to be processed in the Wiki.

***

01-01-2024: [release v.16](https://github.com/kamilsss655/uv-k5-firmware-custom/releases/tag/v.16)

**Features**
* New filter bandwidths (thanks to @spm81):
  * 8.33kHz
  * 6.25kHz
  * 5kHz

**Improvements**
* Squelch is now more sensitive in HF bands
* Improved reception of weak signals due to dynamic filter bandwidths which auto lower bandwidth when signal received is low
* S-level meter changes:
  * calibrated for all the bands (S1 on all bands, max gain, no antenna) to better indicate relative signal strength
  * unified so now main app as well as spectrum show the same values

**Changes**
  * `W/N` menu moved to position 2 and renamed to `Bandw`  **(Is 10 in v.15)**
  * Bandwidth is displayed in a new format ie. `12.5k` instead of `N`
