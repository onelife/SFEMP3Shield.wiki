# SFEMP3Shield
**SFEMP3Shield** is forked from [Arduino_Library-vs1053_for_SdFat](https://github.com/mpflaga/Arduino_Library-vs1053_for_SdFat) with audio recording (OGG format) function.

## Audio Recording
* The function is implemented according to [VS1053 Ogg Vorbis Encoder Application](http://www.vlsi.fi/en/support/software/vs10xxapplications.html).
  * Version: 1.70c
  * Updated: 2012-11-16

## Plugin Files (*.053)
* \*.053 files are converted from \*.plg by [vs_plg_to_bin.pl](../blob/master/plugins/vs_plg_to_bin.pl)
* en[AA]k[B]q5.053 files are profiles used by audio recording function
  * AA: Sampling rate
  * B: Number of channels, 1 (mono) or 2 (stereo)

## Run Example "OggPlayer"
The example is tested on [Arduino_MP3_shield_board_with_TF_card board](http://www.geeetech.com/wiki/index.php/Arduino_MP3_shield_board_with_TF_card).

![Image of Arduino_MP3_shield_board_with_TF_card](../blob/master/docs/Arduino_MP3_shield_board_with_TF_card/shield.jpg?raw=true)

![Image of Arduino_MP3_shield_board_with_TF_card pinout](../blob/master/docs/Arduino_MP3_shield_board_with_TF_card/pinout.jpg?raw=true)
* Install "SdFat" library
* Copy SFEMP3Shield library to Arduino libraries directory
* (Option) Copy plugin "[patches.053](../tree/master/plugins)" to SD card root directory, which is required by "vs_init" function
* Copy "[en[AA]k[B]q5.053](../tree/master/plugins)" to SD card root directory when `#define PROFILE_LOADER PLG_LOADER`
* Copy "[en[AA]k[B]q5.img](../tree/master/plugins)" to SD card root directory when `#define PROFILE_LOADER IMG_LOADER`
* Compile and run the example
* Open "Serial Monitor" with "No line ending" and "115200 baud"
  * Send 'c' to start recording sound
  * Send 's' to stop
  * Send 'l' to list playable files
  * Send the file index number (e.g. 00001) to play