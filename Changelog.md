## WIP
* Camera: SEMC image & video stabilization
* Camera: Fix preview without hacking the app
* Camera: Build HAL from x10 sources
* SELinux bringup

## Nightly build 201307xx
* Latest cm10.1 changes
* Updated kernel to 3.4.54
* More SELinux changes (still disabled)
* Recovery: Update wipe data option confirmation
* Recovery: Add sdparted option to partition in ext4 fstype
* Recovery: Enable partition sdcard when non vfat fstype2 option is used in recovery.fstab
* Recovery: Fix partition sdcard menu options

## Nightly build 20130722
* Latest cm10.1 features
* Auto detect sdcard fstype & partition in recovery
* Initial SELinux policy
* liblights: don't apply gamma curve to backlight
* Update auto brightness levels
* Lowmemorykiller: revert fuji update, revert nAa 3.0.31 lmk, use plain CAF 3.4 lmk
* recovery: Add power off & reboot to bootloader mode in advanced menu

## Nightly build 20130719 (shufuking)
* Latest cm10.1 features
* Wifi updates
* Update charger drivers (part 3 - bq24185)
* Fixed cLock hdpi layout
* Updated kernel to 3.4.53

## Nightly build 20130717 (shufuking)
* Latest cm10.1 features
* Allow lowest brightness possible
* Update charger drivers (part 2 - msm usb changes, battery_chargalg & semc charger arch)

## Nightly build 20130714 (shufuking)
* Latest cm10.1 features
* Lower minimum brightness
* Update charger drivers (part 1 - bq27520)
* Enable SELINUX support in kernel

## Nightly build 20130711 (shufuking)
* Latest cm10.1 features
* Wifi built from hardware/ti/wlan
* Cleanup device sources

## Nightly build 20130630
* Latest cm10.1 features
* Fixed bootlogo for HDPI devices
* Kernel & ramdisk compressed with LZ4 (faster boot times)
* Enabled repeatable keys in CWM
* Updated kernel defconfigs (might improve performance/stability)
* Added Advanced settings for controlling button/keyboard backlight
* Camera: Fixed force close on switch to front camera
* Camera: Additional SEMC scene modes: document, backlight, backlight-portrait
* Lowmemorykiller from fuji 3.4 (RAM management improvement)
* Update kernel to 3.4.51
* ROW io scheduler updates
* IPv6 updates

## Build 20130617
* Latest cm10.1 features
* Added red-eye flash mode in camera
* Fixed 6MP & 8MP camera (decreased available ram to 366MB on phones with 8MP camera)
* Fixed urushi torch
* Update kernel to 3.4.49
* Testing increased PMEM_SF to fix "out of pmem" soft reboots on hdpi devices
* Remove GooManager since goo.im support is dropped
* Disable wifi undervolt
* New animated boot logo by Steph310
* LZO compressed ramdisk
* New offline charging animation by Steph310
* Huge cleanup of mogami board
* Not enough rainbows, 1 star uninstall ;)
* Interactive governor updates
* Added BFQ io scheduler
* Added power off option in CWM
* Increased min cpu frequency when using a2dp to fix lag

## Build 20130604-05
* Latest cm10.1 features
* Based on nAa 3.4.45, updated to 3.4.47
* Kernel built with android's gcc 4.6
* Updated leds & proximity sensor kernel drivers from sony blue
* Updated liblights from sony blue:
* -Added ability to customize battery charging led color
* -Soft reboot when testing LED notifications seems to be gone
* -Soft dim of leds
* Fixed mass storage speed
* Fixed boot logo display
* Fixed device serial number display
* Added support for usb disk host
* Added support for usb otg without using a hub for low-power devices
* Many changes in media_profiles & media_codecs
* Changes in display packages
* Fixed bluetooth headset sound while in call
* Fixed 4.2 camera preview (also removed LegacyCamera)
* Fixed face detection
* Added all extra supported camera resolutions from our libs (6mp, 4.5mp, 3.7mp, 2mp, WXGA & WQVGA)
* Fixed adb root & adb sideload
* Testing increased volume output
* Testing wifi direct
* Updated USB IDs (might fix MTP/PTP mode on linux)
* New boot logo by Steph310

## Kernel 20130516
* Fix offline charging & probably all charging problems.
* Disable wifi undervolt to investigate the wifi drops avoiding possible problems caused by undervolting.

## Build 20130515
* Latest cm10.1 features
* Switched to nAa 3.4 kernel
* msm_fb many fixes for 4.2
* Fixed banding issue for 4.2
* ROW IO scheduler by default
* netfilter bug fixes
* cpu governors: fixes for ondemand and interactive. Added boostpulse interface
* cpu governors: added smartassV2 and smartassH3
* SIO IO scheduler support
* Fix for coconut camera button
* Disabled CIFS
* Faster boot times
* Many updates & fixes in bluedroid & wpa_supplicant from TI
* Enabled new FM app
* Enabled new FM radio kernel implementation (everything works except FM audio routing)
* New wifi & fm firmware
* Using newer display repositories by arco with improved 3.4 compatibility
* Many updates involving display
* Fix accidental triggering of the buttons while swiping on the touchscreen
* Fix USB tethering
* Fix too high minimum brightness level

## _Test_ kernel 20130506
* Partial bootlogo fix
* Changes in ondemand & interactive governors (possible fix for stuck max frequency & battery drain)
* Disabled wifi undervolt (possible fix of drops & random reboots when using wifi)

## Build 20130502-03
* Latest cm10.1 features
* Latest nAa kernel merges
* Increased pmem to avoid reboots
* First build for urushi/coconut/satsuma
* Initial bluetooth support

## _Test_ Build 20130427
* Latest cm10.1 features
* First hallon build with nAa 3.0.8 kernel
* Testing some audio changes (incall & voice search)
* Testing gps improvements
* Added ROW io-scheduler
* Video & audio recording
* Added SIO io-scheduler
* Added smartass2 & smartassH3 governors
* Testing notification light options soft reboot fix (cm10.1 upstream merge)

## _Test_ Build 20130424
* latest cm10.1 features
* latest changes from FXP cm10
* first haida build with nAa 3.0.8 kernel
* integrate GooManager for updates

## Build 20130415-16
* latest cm10.1 features
* latest changes from FXP cm10
* testing kernel changes to fix random reboots
* first smultron/mango/haida build

## Build 20130409
* latest cm10.1 features
* latest changes from FXP cm10
* first hallon build