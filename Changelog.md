## Won't fix unless some miracle happens:
* FM Radio
* ANT+
* HDMI
* OTA updates

## Alpha build 201611xx - cm-14.1
* Latest cm14.1 changes

## Nightly build 20161109 - cm-13.0
* Latest cm13.0 changes
* Included Google's security bulletins up to October 1st 2016
* Fixed CVE-2014-4655, CVE-2015-2686, CVE-2015-4177, CVE-2015-7515, CVE-2015-8830, CVE-2015-8839, CVE-2016-0819, CVE-2016-2059, CVE-2016-2384, CVE-2016-2468, CVE-2016-2475, CVE-2016-2504, CVE-2016-2545, CVE-2016-2546, CVE-2016-2547, CVE-2016-2549, CVE-2016-2847, CVE-2016-3134, CVE-2016-3135, CVE-2016-3138, CVE-2016-3156, CVE-2016-3768, CVE-2016-3809, CVE-2016-3951, CVE-2016-4470, CVE-2016-4482, CVE-2016-4486, CVE-2016-4569, CVE-2016-4578, CVE-2016-4805, CVE-2016-4998, CVE-2016-5342, CVE-2016-5829, CVE-2016-6683, CVE-2016-6828, CVE-2016-7042, CVE-2016-7117, CVE-2016-7910, CVE-2016-7911, CVE-2015-8962, CVE-2016-2184, CVE-2015-8963, CVE-2016-6136, CVE-2016-6738, CVE-2015-8964, CVE-2016-7915
* Updated f2fs to latest f2fs-stable linux-3.4.y code
* Added lzma compression for kernel and ramdisk, possibly allowing devices with bad blocks to flash the smaller boot.img
* disabled signature checking in recovery to allow flashing the growing LX zips more reliably

## Nightly build 20161025 - cm-11.0
* Included Google's security bulletins up to October 1st 2016 (except libpng patches from July bulletin)
* Fixed CVE-2014-4655, CVE-2015-2686, CVE-2015-4177, CVE-2015-7515, CVE-2015-8830, CVE-2015-8839, CVE-2016-0819, CVE-2016-2059, CVE-2016-2384, CVE-2016-2468, CVE-2016-2475, CVE-2016-2504, CVE-2016-2545, CVE-2016-2546, CVE-2016-2547, CVE-2016-2549, CVE-2016-2847, CVE-2016-3134, CVE-2016-3135, CVE-2016-3138, CVE-2016-3156, CVE-2016-3768, CVE-2016-3809, CVE-2016-3951, CVE-2016-4470, CVE-2016-4482, CVE-2016-4486, CVE-2016-4569, CVE-2016-4578, CVE-2016-4805, CVE-2016-4998, CVE-2016-5342, CVE-2016-5829, CVE-2016-6683, CVE-2016-6828, CVE-2016-7042, CVE-2016-7117
* Marked SD as nonremovable in kernel: Reduces time spent in mmc1_detect wakelock
* Removed SD eject option from settings
* Added lzma compression for kernel and ramdisk, possibly allowing devices with bad blocks to flash the smaller boot.img

## Nightly build 20160417 - cm-13.0
* Latest cm13.0 changes
* Included Google's security bulletins up to April 1
* Fixed CVE-2016-0774

## Nightly build 20160417 - cm-11.0
* Included Google's security bulletins up to April 1
* Enabled high-end graphic effects by default
* Redesigned LegacyXperia Center
* Changed to half-resolution boot animation to reduce boot time
* Actually using lz4 to compress zRAM
* Updated yaffs to latest upstream code
* Removed deprecated WhisperPush & CMAccount
* Added workaround for urushi flash. More info [here](http://review.msm7x30.org/1119)
* Fixed Yahoo weather in LockClock
* Fixed CVE-2015-5697, CVE-2015-8539, CVE-2015-8215, CVE-2015-7509, CVE-2015-8785, CVE-2015-7550, CVE-2016-0723, CVE-2015-1805, CVE-2016-0728, CVE-2015-7872, CVE-2016-0821, CVE-2016-0774

## Nightly build 20160326 - cm-13.0
* Latest cm13.0 changes
* Included Google's security bulletins up to March 1
* Fixed CVE-2015-5697, CVE-2015-8539, CVE-2015-8215, CVE-2015-7509, CVE-2015-8785, CVE-2015-7550, CVE-2016-0723, CVE-2015-1805, CVE-2016-0728, CVE-2015-7872, CVE-2016-0821
* Updated f2fs to latest f2fs-stable linux-3.4.y code
* Replaced low resource fake material progress spinner with simple boot dialog

## Nightly build 20160227 - cm-13.0
* Latest cm13.0 changes
* Initial public build
* Included Google's security bulletins up to February 1
* WARNING: Switched to emulated storage. More info [here](https://github.com/LegacyXperia/Wiki/wiki/Installing-Marshmallow)
* Marked SD as nonremovable in kernel: Reduces time spent in mmc1_detect wakelock
* Removed SD eject option from settings
* Fixed charger led staying always on
* Replaced aosp Camera2 with Snap camera app
* Changed to half-resolution boot animation to reduce boot time
* Actually using lz4 to compress zRAM
* Updated yaffs to latest upstream code
* Added workaround for urushi flash. More info [here](http://review.msm7x30.org/1119)
* Added low resource fake material progress spinner to improve dex2oat time

## Nightly build 20160216 - cm-12.1
* Latest cm12.1 changes
* Final build of cm-12.1 (End Of Life)
* Fixed Yahoo weather in LockClock

## Nightly build 20160212 - cm-12.1
* Latest cm12.1 changes
* Included Google's security bulletins up to February 1
* Marked SD as nonremovable in kernel: Reduces time spent in mmc1_detect wakelock
* Removed SD eject option from settings
* Fixed charger led staying always on
* Changed to half-resolution boot animation to reduce boot time
* Actually using lz4 to compress zRAM
* Updated yaffs to latest upstream code
* Removed deprecated WhisperPush & CMAccount
* Added workaround for urushi flash. More info [here](http://review.msm7x30.org/1119)

## Nightly build 20151206 - cm-12.1
* Latest cm12.1 changes
* Included Google's security bulletins up to November 1
* Included latest wpa_supplicant vulnerability fixes
* Fixed a2dp issues with LPA
* Enabled LPA by default
* Fixed interactive governor above_hispeed_delay
* Updated BFQ from BFQ-v7r5 to BFQ-v7r8
* Tuned CFQ IO scheduler for non-rotational storage
* Updated LMK
* Set default IO scheduler to BFQ
* Added support for IPv6 tethering
* Materialized LegacyXperia Center
* Added cpu boost hint when launching apps
* Fixed CVE-2015-8019

## Nightly build 20151116 - cm-11.0
* Included Google's security bulletins up to November 1
* Included latest wpa_supplicant vulnerability fixes
* Included missing vulnerability fixes for CVE-2015-1474 & CVE-2015-3845
* Fixed a2dp issues with LPA
* Enabled LPA by default
* Fixed interactive governor above_hispeed_delay
* Updated BFQ from BFQ-v7r5 to BFQ-v7r8
* Tuned CFQ IO scheduler for non-rotational storage
* Updated LMK
* Set default IO scheduler to BFQ
* Backported ioprio tuning from cm-12.1
* Added support for IPv6 tethering
* Fixed CVE-2015-8019

## Nightly build 20150830 - cm-11.0
* Fixed more libstagefright vulnerabilities
* Fixed CVE-2015-1534

## Nightly build 20150831 - cm-12.1
* Latest cm12.1 changes
* Fixed more libstagefright vulnerabilities
* Fixed CVE-2015-1534

## Nightly build 20150810 - cm-11.0
* Fixed libstagefright vulnerabilities

## Nightly build 20150723 - cm-12.1
* Latest cm12.1 changes
* Use upstream gp2a proximity sensor kernel driver (zeus)
* Fixed CVE-2015-5366
* Decreased zRAM size to 128MB
* Added support for DM9601 based USB ethernet
* Fixed mounting of non-FAT formatted SD cards
* Set FIOPS as default IO scheduler instead of ROW
* Updates & fixes for LPA
* Testing lowmemorykiller changes to improve zRAM OOM issues

## Nightly build 20150722 - cm-11.0
* Latest cm11.0 changes
* Updated yaffs2 to latest upstream version
* Disabled SPARSEMEM
* Cleaned up unused kernel configs
* Disabled spammy logs of some kernel drivers
* Compressed kernel with gzip instead of lzo (saves about 500KB on boot.img)
* Applied android recommended configs in kernel
* Added USB ethernet support on mogami devices
* Fixed CVE-2015-5366
* Decreased zRAM size to 128MB
* Added support for DM9601 based USB ethernet
* Readded TARGET_ARCH_LOWMEM
* Set FIOPS as default IO scheduler instead of ROW
* Updates & fixes for LPA
* Testing lowmemorykiller changes to improve zRAM OOM issues

## Nightly build 20150606 - cm-12.1
* Latest cm12.1 changes
* Updated yaffs2 to latest upstream version
* Disabled SPARSEMEM
* Cleaned up unused kernel configs
* Disabled spammy logs of some kernel drivers
* Compressed kernel with gzip instead of lzo (saves about 500KB on boot.img)
* Reverted opensource offline charging since it causes boot issues
* Set dalvik.vm.dex2oat-filter=balanced
* Applied android recommended configs in kernel
* Added USB ethernet support on mogami devices
* Fixed CVE-2015-3339
* Readded wake flags to keyboard layout for iyokan/mango

## Nightly build 20150513 - cm-12.1
* Latest cm12.1 changes
* Initial public build
* Rebased kernel on top of CAF LA.AF.1.1-02510-8064.0
* Fix CVE-2014-9715, CVE-2015-2922, CVE-2015-2041, CVE-2015-1863 & CVE-2015-3636
* Use -O2 instead of -Os for faster zram and disk performance
* Updated libril to v11 (for 5.1)
* Re-enabled MDP composition
* Enabled ART small mode
* Disabled dex2oat watchdog

## Nightly build 20150510 - cm-11.0
* Latest cm11.0 changes
* Fix CVE-2015-3636 & CVE-2015-0973
* Reverted keyboard layout changes until further testing

## Nightly/beta2 build 20150506 - LegacyXperiaAOSP 5.1.1
* Updated base to 5.1.1
* Rebased kernel on top of CAF LA.AF.1.1-02510-8064.0
* Fix CVE-2014-9715, CVE-2015-2922, CVE-2015-2041, CVE-2015-1863 & CVE-2015-3636
* Use -O2 instead of -Os for faster zram and disk performance
* Updated libril to v11 (for 5.1)
* Re-enabled MDP composition

## Nightly build 20150430 - cm-11.0
* Latest cm11.0 changes
* Fix CVE-2014-9715, CVE-2015-2922, CVE-2015-2041 & CVE-2015-1863
* Use -O2 instead of -Os for faster zram and disk performance
* Re-enabled MDP composition
* Testing hardware key layout changes for mango/iyokan:
 - Map globe key to language switcher instead of caps lock
 - Use correct default qwerty map
 - Fix SYM key mapping & quote escaping in keyboard layouts
 - Cleanup cyrillic2 layout

## Nightly build 20150406 - cm-11.0
* Latest cm11.0 changes
* Disable fading text edges (like in lollipop - increases performance)
* Disable dialer lookup by default, speed up dialer/incall UI
* Fix deep sleep when Bluetooth is on (thanks to Kirill Antonik)

## Nightly build 20150401 - cm-12.0
* Latest cm12.0 changes
* Fix incall audio on BT headset
* Fix FREAK SSL/TLS vulnerability
* Fix CVE-2014-8173 & CVE-2015-1420
* Fix Google Play Services wakelocks
* Set max background services to 8 again (previously 4)
* Use HWUI_COMPILE_FOR_PERF and config_sf_limitedAlpha from AOSP for some extra performance
* Add CPU Voltage Control support in kernel
* Add support for display color calibration (KCAL)
* Add support for f2fs formatted /data partition
* Disable dialer lookup by default, speed up dialer/incall UI
* Fix deep sleep when Bluetooth is on (thanks to Kirill Antonik)
* Revolutionary feature of revolution

## Nightly/beta1 build 20150330 - LegacyXperiaAOSP 5.1
* Update from 5.0.2 to 5.1 AOSP base
* LMK settings rolled back to AOSP
* Fix FREAK SSL/TLS vulnerability
* Fix CVE-2014-8173 & CVE-2015-1420
* Track improved LatinIME with gesture support
* Added support for f2fs formatted /data partition
* Added LegacyXperiaAOSP tab in settings -> button backlight, vibrator intensity etc
* Added current build version info to about phone
* Enable home button wake by default
* New material LegacyXperia kernel splash
* Testing BOARD_EGL_WORKAROUND_BUG_10194508 flag

## Nightly build 20150326 - cm-11.0
* Latest cm11.0 changes
* Fix Google Play Services wakelocks
* Remove config_sf_limitedAlpha overlay
* Remove qcom hardware mp3 decoder

## Nightly build 20150318 - cm-11.0
* Latest cm11.0 changes
* Fix incall audio on BT headset
* Fix offline charging
* Fix FREAK SSL/TLS vulnerability
* Fix CVE-2014-8173 & CVE-2015-1420
* Fix wakelocks introduced by opensource libril
* Set max background services to 8 again (previously 4)
* Use HWUI_COMPILE_FOR_PERF and config_sf_limitedAlpha from AOSP for some extra performance
* Add CPU Voltage Control support in kernel
* Add support for display color calibration (KCAL)

## Nightly/alpha2 build 20150316 - LegacyXperiaAOSP 5.0.2
* Fix CPU governor being always set to performance, makes battery drain lower - clean leftovers from CM's performance profiles
* Change the amount of background services from 4 back to 8
* Use HWUI_COMPILE_FOR_PERF and config_sf_limitedAlpha from AOSP for some extra performance
* LMK related changes in frameworks/base
* Add missing apns.xml
* Add CPU Voltage Control support in kernel
* Add material Calendar app
* Testing updated yaffs2 kernel driver

## Nightly build 20150313 - cm-12.0
* Latest cm12.0 changes
* Initial public build

## Nightly/alpha1 build 20150313 - LegacyXperiaAOSP 5.0.2
* Latest changes from AOSP - android_5.0.2_r1
* Initial support for msm7x30 in AOSP
* All device and kernel features are up to date with cm11 and cm12 sources. Platform manifest for AOSP can be found on https://github.com/LegacyXperiaAOSP

## Nightly build 20150309 - cm-11.0
* Latest cm11.0 changes
* Updated zeus WiFi memory preallocation code (should fix power on/off issues)
* Set max background services to 4 (previously 8)
* Fixed zeus BT MAC address
* Fixed zeus WiFi MAC address
* Imported latest f2fs source from official 3.4 backport branch
* Security fixes for CVE-2014-4323, CVE-2014-9529, CVE-2014-9683, CVE-2014-5206, CVE-2014-7970, CVE-2014-9683, CVE-2014-8160, CVE-2015-1465
* Enabled NEON optimized AES and SHA1 crypto routines
* Changed all memory heaps to CMA (~25-30MB more available RAM) (thanks to Blefish)
* Removed ability to use Android device as USB keyboard/mouse (unstable)
* Use opensource libril (thanks to Blefish)
* Fix Wi-Fi drops on mogami devices (thanks to Kirill Antonik)
* Testing enlarged lockpattern on MDPI screens11.0 changes
* Updated zeus WiFi memory preallocation code (should fix power on/off issues)
* Set max background services to 4 (previously 8)
* Fixed zeus BT MAC address
* Fixed zeus WiFi MAC address
* Imported latest f2fs source from official 3.4 backport branch
* Security fixes for CVE-2014-4323, CVE-2014-9529, CVE-2014-9683, CVE-2014-5206, CVE-2014-7970, CVE-2014-9683, CVE-2014-8160, CVE-2015-1465
* Enabled NEON optimized AES and SHA1 crypto routines
* Changed all memory heaps to CMA (~25-30MB more available RAM) (thanks to Blefish)
* Removed ability to use Android device as USB keyboard/mouse (unstable)
* Use opensource libril (thanks to Blefish)
* Fix Wi-Fi drops on mogami devices (thanks to Kirill Antonik)
* Testing enlarged lockpattern on MDPI screens

## Nightly build 20150309 - cm-11.0
* Latest cm11.0 changes
* Updated zeus WiFi memory preallocation code (should fix power on/off issues)
* Set max background services to 4 (previously 8)
* Fixed zeus BT MAC address
* Fixed zeus WiFi MAC address
* Imported latest f2fs source from official 3.4 backport branch
* Security fixes for CVE-2014-4323, CVE-2014-9529, CVE-2014-9683, CVE-2014-5206, CVE-2014-7970, CVE-2014-9683, CVE-2014-8160, CVE-2015-1465
* Enabled NEON optimized AES and SHA1 crypto routines
* Changed all memory heaps to CMA (~25-30MB more available RAM) (thanks to Blefish)
* Removed ability to use Android device as USB keyboard/mouse (unstable)
* Use opensource libril (thanks to Blefish)
* Fix Wi-Fi drops on mogami devices (thanks to Kirill Antonik)
* Testing enlarged lockpattern on MDPI screens

## Nightly build 20141224 - cm-11.0
* Latest cm11.0 changes
* Updated bootlogo (removed cyngn logo)
* All partitions are mounted on fstab (android standard way) instead of init
* Enabled SD eject option on zeus

## Nightly build 20141113 - cm-11.0
* Latest cm11.0 changes
* Included extra firmware to fix touchscreen on some mango devices
* Backported f2fs from kernel 3.17
* Backported ext4 bugfixes from kernel 3.4.104
* Backported zram from kernel 3.17
* Backported lz4 from kernel 3.17
* Backported slub from kernel 3.4.104
* Use lz4 compression for zram
* Removed deprecated pmem code from kgsl, rotator, mdp & mogami board
* Improved lowmemorykiller values for low-ram devices from CAF
* Merge branch 'kk_2.7_rb1.43' from CAF kernel
* Security fixes for CVE-2014-7825 & CVE-2014-7826
* Removed default live wallpapers (not recommended for low-ram devices)
* Initial bcmdhd configuration for zeus Wi-Fi (MAC address not implemented yet)
* Initial bluetooth configuration for zeus (MAC address not implemented yet)
* Testing fix for landscape lockscreen layout

## Nightly build 20141006 - cm-11.0
* Latest cm11.0 changes
* Replace kernel as3676 LED driver with the stock ICS one. Includes the following bugfixes:
- Torch not blinking together with notifications on urushi
- Keyboard not blinking together with notifications on mango/iyokan
- Music light should be working again on coconut
- Users are able to tweak the LED max current again, like in previous android versions and early nAa kernel versions
- Fading led effect is removed since the old driver doesn't support it (at least not yet)
- Removed ugly camera hacks for urushi that fixed torch when using the newer led driver
* Removed button backlight indication while booting in recovery - only the notification LED is used now
* Removed solid blue notification LED while in recovery
* Disabled WiFi Direct support - mogami
* Fixed WiFi hotspot - mogami
* Testing SDIO changes from stock kernel that could improve WiFi - mogami
* Included nAa spi_qsd workarounds for cy8ctma300_touch - zeus
* Testing fix for qdsp5v2 crashes on certain operations (like using Viber)
* Security fix for CVE-2012-6657
* Increased ZRAM swap size to 192MB
* Set background app limit to 16
* Set background services limit to 8
* Disabled stereo recording flag again on coconut to fix speaker issues
* Updated MMC kernel drivers
* Camera: set semc-focus-area correctly
* Added scrolling to the light picker dialog to fix issues on mdpi devices

## Nightly build 20140906 - cm-11.0
* Latest cm11.0 changes
* Enabled qcom hardware mp3 decoder - Fixes music cuts/stutters
* Testing patch for GPS staying on when turned off
* Security fix for CVE-2014-4943
* Readded touchscreen fw loader on coconut/mango/satsuma/smultron/iyokan
* Re-enabled BLE for testing
* Testing kernel changes that might fix the suspend_backoff & BT battery drain issues
* Use FFMPEG codec for WMA playback
* Clear splash screen a bit later to prevent blank screen between bootlogo & bootanimation
* Disabled low memory dalvik flag to improve user experience
* Added support for fast charge in kernel (detects USB charging as AC) - disabled by default
* Added experimental patches for WiFi Direct support on wl12xx
* Cherry picks:
- Camera: Take pictures with headset button
- Camera: Stop cancelling autofocus every KEY_FOCUS_TIME seconds - prevents loss of focus in camcorder
- Added Screen Off option for buttons double-tap/long press
- a2dp: disable music autoplay on connect based on settings
- Show devices connected to the WiFi hotspot

## Nightly build 20140814 - cm-11.0
* Latest cm11.0 changes
* Updates to WiFi & BT from omapzoom d-kitkat-mr2.1-release branch
* Fixed support for screen casting (eg. Chromecast) - untested
* Fixed default IO scheduler not being set to row after clean install
* Experimental pmem->ion wrapper
* Fixed volume down recovery key detection on zeus/phoenix

## Nightly build 20140718 - cm-11.0
* Latest cm11.0 changes
* Updated power HAL & fixed frequencies
* Updated partition mount procedure (might reduce long boot times)
* Removed some ffmpeg codecs to use google's equivalents
* Added 5MB of RAM to SF heap (reduces free RAM by 5MB)
* Increased MM CMA heap to 48MB to fix potential issues with video encoder/decoder
* Disabled KSM in kernel since it's incompatible with the latest CMA changes
* Fixed smartassV2 boostpulse interface (it never worked)
* Fixed Trebuchet blurry/oversized icons after 4.4.3 merge
* Enabled swipe feature in CWM
* Disabled broken in-call noise suppression

## Nightly build 20140702 - cm-11.0
* Latest cm11.0 changes
* Updated to Android 4.4.4
* Re-enabled high brightness mode in Torch (all except urushi)
* Fixed ADB sideload
* Make PMEM_ADSP heap use CMA: makes ~47MB on devices with 8MP camera or ~31MB on devices with 5MP camera available to userspace when not used by camcorder
* Updated BFQ from BFQ-v7r4 to BFQ-v7r5
* Updated interactive CPU governor
* Various CMA bugfixes
* Various kernel bug & security fixes
* Readded boostpulse interface to ondemand

## Nightly build 20140619 - cm-11.0
* Latest cm11.0 changes
* Reverted PMEM_ADSP fmem changes - fixed camcorder
* Disabled qcom AAC encoder - fixed camcorder
* Fixed Trebuchet crashes
* Enabled true 720p camcorder @30fps
* Enabled stereo camcorder recording
* Testing:
 * Updated BT serial driver
 * Apply IO scheduler to all partitions
 * Alternative way to solve the crashes after hot reboot 

## Nightly build 20140611 - cm-11.0
* Latest cm11.0 changes
* Updated to Android 4.4.3
* Fixed futex local privilege escalation (CVE-2014-3153)
* Fixed a bunch of OpenSSL vulnerabilities (http://www.openssl.org/news/secadv_20140605.txt)
* Fixed offline charing animation
* Fixed Privagy Guard settings for apps moved to SD reset to default on reboot
* Updated BFQ IO scheduler to v7r4
* Enabled deadline IO scheduler
* Various audio HAL updates
* Fixed FFMPEG plugin not being included in previous builds
* Ability to use Android device as USB keyboard/mouse (requires https://play.google.com/store/apps/details?id=remote.hid.keyboard.client)
-- Steps:
  * Start ADB Debugging
  * Start app
  * Connect device to system via USB cable

## Nightly build 20140603 - cm-11.0
* Latest cm11.0 changes
* Kernel:
 * Increased pmem_adsp size by 0.2MB to fix booting after the fmem changes
 * Testing changes for Bluetooth battery drain
 * Fixed null pointer exception which lead to kernel panic
 * Various SELinux bugfixes

## Nightly build 20140531 - cm-11.0
* Latest cm11.0 changes
* Fixed SystemUI crashes, lockups & soft reboots
* Updated kitkat adreno GPU libs from Galaxy S3 (d2lte) (Tag AU_LINUX_ANDROID_KK_2.7_RB1.04.04.00.007.018)
* Updated BFQ IO scheduler to v7r3
* Fixed several kernel security vulnerabilities (CVE-2014-0196, CVE-2014-3145, CVE-2014-3144, CVE-2014-3122, CVE-2014-2851, CVE-2014-2523)
* Bumped mic & speaker volumes to nAa kernel level
* Make ION MM heap use CMA: makes ~26MB of RAM available to userspace when not used by video encoder/decoder
* Make PMEM_ADSP heap use fmem: makes ~47MB on devices with 8MP camera or ~31MB on devices with 5MP camera available to userspace when not used by camcorder
* Rebased kernel on top of latest CAF kk_2.7-stable changes
* Testing fix for media storage crashes after hot reboot
* Updated KSM for better power consumption

## Nightly build 20140512 - cm-11.0
* Latest cm11.0 changes
* Updated to Android 4.4.2_r2
* New kernel based on kk_2.7-stable CAF branch
* Enabled ION for everything except camera
* Enabled VSYNC (aka Project Butter)
* Updated audio HAL (various updates/bugfixes)
* Use display-caf/media-caf instead of display-legacy/media-legacy
* Updated adreno GPU libs from Galaxy S3 (d2lte)
* Disabled KSM by default to improve performance
* Fixed device always booting to recovery after rebooting to bootloader
* Updated zRAM from kernel 3.14
* Enabled hid-sony kernel driver for PS3 controller
* Enabled hid-wiimote kernel driver for wiimote
* New bootlogo by JovieBrett
* Fixed video recording delay
* Fixed Google maps flickering
* Added landscape support in dialer & in-call UI (for Mini Pro/Pro)
* Fixed custom cpu clocks & governor not persisting after reboot
* Removed some unused SEMC audio code from kernel

## Nightly build 20140319 - cm-11.0
* Latest cm11.0 changes
* Updated kernel to 3.4.82
* Updated BFQ io scheduler
* Corrected device name/manufacturer
* Enabled Sony apps in market
* Fixed legacy webview
* Allow .tar backups in CWM
* Allow disabling video stabilization in camera app
* Moved MiniPro/Pro keyboard layouts to separate apk (MogamiKeypad)
* Updated USB PIDs

## Release build 20140303 - cm-10.2
* Latest cm10.2 changes
* Updated kernel to 3.4.82
* Updated BFQ io scheduler
* Corrected device name/manufacturer
* Enabled Sony apps in market
* Boot 2 seconds faster in CWM

## Release build 20140302 - cm-10.1
* Latest cm10.1 changes
* Updated kernel to 3.4.82
* Enable back camera mic
* Revert: hardware acceleration optimization for low mem devices
* Add option to enable High End graphic effects in performance settings
* Removed touchscreen fw loader on coconut/mango/satsuma/smultron/iyokan
* Removed animated bootlogo
* Fixed camera timelapse mode
* Fixed cyrillic hardware keyboard layout on mango/iyokan
* Fixed lockscreen PIN layout on coconut/mango/satsuma/smultron
* Backported extra_free_kbytes from KitKat
* Enabled Qualcomm bionic optimizations
* Allow .tar backups in CWM
* Re-enable CWM SD card partitioning settings
* Corrected device name/manufacturer
* Kernel changes:
 - Updated msm_serial_hs driver (affects bluetooth)
 - Updated mmc code to CAF jb_2.5 branch (affects SD performance)
 - Updated zRAM for better performance
 - Updated lowmemorykiller
 - Added exFAT filesystem support
 - Added NTFS rw support
 - Added profiling (oprofile) support
 - Updated ondemand bootspulse frequency
 - Boot with 1GHz instead of 1.2GHz by default
 - Removed SmartassH3 governor (It's 100% same as smartassv2)
 - Updated BFQ io scheduler

## Release candidate 3 build 20140207 - cm-10.2
* Latest cm10.2 changes
* Updated kernel to 3.4.77
* Fixed lockscreen PIN layout on coconut/mango/satsuma/smultron
* zRAM updates
* Updated exFAT kernel driver
* Performace profiles update: powersave: max 768MHz, balanced: min 122MHz
* Backported extra_free_kbytes from KitKat
* Disable in-call noise suppression (for real this time)
* Small conservative governor update
* Added LegacyXperia Center
* Testing updated wl12xx kernel driver & firmware
* Fixed reboot to recovery
* Disabled kernel NTFS driver (CM uses ntfs-3g userspace driver)
* Made exfat driver built-in instead of module
* Testing change to allow .tar backups in CWM
* Fixed coconut proximity sensor

## Nightly build 20140203 - cm-11.0
* Latest cm11.0 changes
* Revert: Testing change/fix for app2sd applications
* Small conservative governor update
* Added LegacyXperia Center
* Testing updated wl12xx kernel driver & firmware
* Fixed reboot to recovery
* Disabled kernel NTFS driver (CM uses ntfs-3g userspace driver)
* Made exfat driver built-in instead of module
* Fixed Trebuchet layout

## Nightly build 20140121 - cm-11.0
* Latest cm11.0 changes
* Updated kernel to 3.4.77
* Fixed lockscreen PIN layout on coconut/mango/satsuma/smultron
* Updated wpa_supplicant/hostapd for KitKat from TI
* Fixed wifi hotspot
* Testing change/fix for app2sd applications
* zRAM updates
* Updated exFAT kernel driver
* Performace profiles update: powersave: max 768MHz, balanced: min 122MHz
* Excluded extra LatinIME dictionaries
* Enabled KSM by default
* Enabled low_ram prop by default
* Added option to enable High End graphic effects in performance settings
* Use new Trebuchet as the default launcher

## Nightly build 20140113 - cm-11.0
* Latest cm11.0 changes
* Fixed WebView distortion
* Hack: Fixed WebView lags
* Removed SmartassH3 governor (It's 100% same as smartassv2)

## Nightly build 20140111 - cm-11.0
* Latest cm11.0 changes
* Updated kernel to 3.4.76
* Fixed video recording
* Fixed camera timelapse mode
* Ported from cm-10.2: Lockscreen button actions
* Ported from cm-10.2: Camera button actions
* Testing optimization to keep Dialer in memory for faster launch
* Enabled Qualcomm bionic optimizations
* Enabled SD partitioning in CWM recovery
* Enabled KSM by default
* Fixed cyrillic hardware keyboard layout on mango/iyokan
* Kernel changes:
 - Updated msm_serial_hs driver (affects bluetooth)
 - Updated mmc code to CAF jb_2.5 branch (affects SD performance)
 - Updated zRAM for better performance
 - Enabled cleancache
 - Enabled zcache
 - Updated lowmemorykiller
 - Added exFAT filesystem support
 - Added NTFS rw support
 - Added profiling (oprofile) support
 - Updated ondemand bootspulse frequency
 - Boot with 1GHz instead of 1.2GHz by default

## Release candidate 2 build 20140112 - cm-10.2
* Latest cm10.2 changes
* Updated kernel to 3.4.76
* Build zRAM again
* Disabled in-call noise suppression
* Fixed camera timelapse mode
* Enabled Recovery Performance Profiles
* Enabled Qualcomm bionic optimizations
* Enabled SD partitioning in CWM recovery
* Don't overclock on default performance profile
* Fixed cyrillic hardware keyboard layout on mango/iyokan
* Kernel changes:
 - Updated msm_serial_hs driver (affects bluetooth)
 - Updated mmc code to CAF jb_2.5 branch (affects SD performance)
 - Updated zRAM for better performance
 - Enabled cleancache
 - Enabled zcache
 - Updated lowmemorykiller
 - Added exFAT filesystem support
 - Added NTFS rw support
 - Added profiling (oprofile) support
 - Updated ondemand bootspulse frequency
 - Boot with 1GHz instead of 1.2GHz by default
 - Removed SmartassH3 governor (It's 100% same as smartassv2)

## Nightly build 20131225 - cm-11.0
* Latest cm11.0 changes
* Updated to Android 4.4.2
* Updated kernel to 3.4.75
* Camera updates/cleanup
* Revert: Updated zRAM from linux 3.12
* Enabled zRAM by default
* Removed touchscreen fw loader on coconut/mango/satsuma/smultron/iyokan
* Ported from cm-10.2: Lockscreen security settings
* Don't overclock on default performance profile
* Revert: Proximity sensor fix for coconut/mango
* Untested new features:
 - Ported from cm-10.2: Camera features
 - Ported from cm-10.2: Status Bar settings
 - Ported from cm-10.2: Ability to answer call with hardware HOME button
 - Ported from cm-10.2: Sound settings
 - Ported from cm-10.2: Navbar: Fix MDPI & HDPI landscape layout
 - Apollo: Add option for sorting by filename into 'Sort by' menu
 - Use optimized version of bionic for scorpion CPU

## Release candidate 1 build 20131215 - cm-10.2
* Latest cm10.2 changes
* Updated kernel to 3.4.74
* Enabled Performance Profiles
* Camera updates/cleanup
* Revert: Updated zRAM from linux 3.12
* Enabled zRAM by default
* Removed touchscreen fw loader on coconut/mango/satsuma/smultron/iyokan

## Alpha 3 build 20131211 - cm-11.0
* Latest cm11.0 changes
* Fix SD card issues (android.process.media crashes)
* CidKat

## Alpha 2 build 20131210 - cm-11.0
* Latest cm11.0 changes
* Updated to Android 4.4.1
* Repartitioned internal memory layout
* Fixes:
 - Battery indicator alignment
 - PIN/PUK layout
 - Lockscreen clock layout
 - Camera flash in photo mode (urushi)
 - Music distortion on lock/unlock sounds
 - Disable back key on incoming call
 - Gesture typing
* Many bugfixes from CM upstream
* Many bugfixes/small features ported from cm10.1/cm10.2
* Features:
 - APN Settings
 - Mass storage settings
 - DeskClock: Add increasing volume option for alarm clocks
 - DeskClock: Profile support
 - DeskClock: Add back user-defined world cities
 - "Clear all" button on recent apps
 - Hardware key settings
 - Lockscreen shortcut configuration
 - 2G/3G toggle
 - Circle battery
 - Battery with percentage
 - Noise suppression
 - Allow some customization in Launcher
 - Add cLock settings back to lockscreen settings
 - Allow configuration of wake on plug behavior
 - Allow configuration of country code for wifi
 - Display rotation settings
 - WhisperPush secure messaging
* Temporarily disabled low ram config to enable 4.4 UI features
* Disabled animated bootlogo to free some /boot partition space
* Added all resolutions in camera
* Enabled Performance Profiles
* Enabled zRAM by default
* Testing a SYM key change on mango & iyokan

## Build 20131204 - cm-10.2
* Latest cm10.2 changes
* Updated kernel to 3.4.70
* Final build of cm-10.2 (End Of Life)
* Revert: misc audio changes
* Revert: hardware acceleration optimization for low mem devices
* Use CM wpa_supplicant_8_ti again
* Disabled animated bootlogo to free some /boot partition space
* Added proximity sensor fix for coconut/mango

## Alpha build 20131127 - cm-11.0
* Latest cm11.0 changes
* Initial KitKat 4.4 build

## Nightly build 20131112 - cm-10.2
* Latest cm10.2 changes
* Experimental: fix for back camera mic
* Experimental: enable in call noise suppression
* Experimental: misc audio changes

## Release candidate 3 build 20131108 - cm-10.1
* Latest cm10.1 changes
* Updated kernel to 3.4.68
* Misc camera fixes
* Misc wifi calibration changes
* Fix urushi torch not turning off on camera close

## Nightly build 20131108 - cm-10.2
* Latest cm10.2 changes
* Updated kernel to 3.4.68
* Fix wifi calibration
* Possible fix for music cuts introduced in latest builds
* Fix urushi torch not turning off on camera close

## Release candidate 2 build 20131104 - cm-10.1
* Latest cm10.1 changes
* Experimental charger changes
* Misc camera fixes
* Misc fixes
* Possible fix for music cuts introduced in latest builds

## Nightly build 20131101 - cm-10.2
* Latest cm10.2 changes
* Updated media libs
* Experimental charger changes
* New wpa_supplicant
* Camera features!

## Release candidate build 20131024 - cm-10.1
* Latest cm10.1 changes
* Updated kernel to 3.4.67
* Removed BT wakelock
* Fixed display on coconut & some smultron models
* Revert hotspot changes

## Nightly build 20131024 - cm-10.2
* Latest cm10.2 changes
* Updated kernel to 3.4.67
* All mdpi: Add support to enable/disable Adaptive Backlight
* Fixed light sensor
* Revert hotspot changes
* Experimental: Enabled some Bluetooth LE stuff

## Nightly build 20131018 (EOL) - cm-10.1
* Latest cm10.1 changes
* Updated kernel to 3.4.66
* Fixed CWM backup/restore
* Camera: Enabled video stabilization
* Camera: Enable 864x480 video recording (will show as 720p in the app)
* Camera: Enable image stabilization & disable scene detection in HDR mode
* Camera: Metering mode support
* Revert: all except urushi: update touchscreen initialization (kernel)

## Nightly build 20131013 - cm-10.2
* Latest cm10.2 changes
* Updated kernel to 3.4.65
* wifi calibration updates
* Power management updates
* Possible fix for DSPManager loss of effects
* bma250: update suspend/resume methods (kernel)
* Configure power management in recovery: ondemand & 1ghz cpu clock
* Testing bluetooth power management changes (kernel)
* Updated zram from linux 3.12 (kernel)
* Testing hardware acceleration optimization for low mem devices
* Increase volume a little bit more (kernel)
* Camera: Enabled video stabilization
* Camera: Enable 864x480 video recording (will show as 720p in the app)
* Camera: Enable image stabilization & disable scene detection in HDR mode
* Camera: Metering mode support

## Nightly build 20131010 - cm-10.1
* Latest cm10.1 changes
* Updated kernel to 3.4.65
* LZO updates (kernel)
* wpa_supplicant updates
* netd updates
* wifi hotspot updates
* Power management updates
* Possible fix for DSPManager loss of effects bug
* all except urushi: update touchscreen initialization (kernel)
* bma250: update suspend/resume methods (kernel)
* Configure power management in recovery: ondemand & 1ghz cpu clock
* Testing bluetooth power management changes (kernel)
* Updated zram from linux 3.12 (kernel)
* Testing hardware acceleration optimization for low mem devices
* Increase volume a little bit more (kernel)

## Nightly build 20131001 - cm-10.2
* Latest cm10.2 changes
* Updated kernel to 3.4.63
* Removed Focal (cm patch)
* Disabled Death Ray (fix bug: torch turns off when screen is locked)
* Initial support for Xperia Play merged in kernel
* Kernel cleanup
* Switch default IO scheduler to CFQ
* Updated wifi driver & firmware to latest officially supported by TI
* Updated all proprietaries from 4.1.B.0.587
* CWM sdcard format
* LZO updates
* wpa_supplicant updates
* netd updates
* wifi hotspot updates

## Nightly build 20130925 - cm-10.1
* Latest cm10.1 changes
* Updated kernel to 3.4.62
* Undervolt wifi for better battery performance
* Updated bma250 (accelerometer) kernel driver from fuji 3.4 kernel
* Updated apds9702 (proximity) kernel driver from fuji 3.4 kernel
* Use standard wpa_supplicant_8 instead of TI variant
* Lower cpu usage a bit when screen is on
* Switch from LZ4 to LZO compression for kernel & ramdisk
* Disabled Death Ray (fix bug: torch turns off when screen is locked)
* Initial support for Xperia Play merged in kernel
* Kernel cleanup
* Switch default IO scheduler to CFQ
* Updated wifi driver & firmware to latest officially supported by TI
* Updated all proprietaries from 4.1.B.0.587
* Added CMAccount (cm patch)

## Nightly build 20130918 - cm-10.2
* Latest cm10.2 changes
* Added support for vibrator intensity tuning
* Updated kernel to 3.4.61
* Fixed variable button/keyboard brightness
* Fixed google update service battery drain (cm patch)
* Added Death Ray torch mode (all devices except urushi)
* Disabled touchscreen undervolt on anzu
* Fixed USB OTG support
* Fixed OpenVPN support
* Improved wifi
* Undervolt wifi for better battery performance
* Updated bma250 (accelerometer) kernel driver from fuji 3.4 kernel
* Updated apds9702 (proximity) kernel driver from fuji 3.4 kernel
* Lower cpu usage a bit when screen is on
* Switch from LZ4 to LZO compression for kernel & ramdisk

## Build 20130908 - cm-10.1
* Latest cm10.1 changes
* Added support for vibrator intensity tuning
* Updated kernel to 3.4.60
* Added Death Ray torch mode (all devices except urushi)
* Disabled touchscreen undervolt on anzu
* Fixed USB OTG support
* Fixed OpenVPN support

## Nightly build 20130828 - cm-10.2
* Latest cm10.2 changes
* Save ~18MB in /system by excluding VideoEditor, sample videos & some ringtones
* Fix coconut compass (east bug)
* Bring the rainbows back!
* Fix camera preview (not stretched, no hacks anymore!)
* Camera panorama
* Face unlock, Hangouts, probably all camera apps fixed
* Updated kernel to 3.4.59
* Set default brightness to 10% (people who want lower can still change it in auto brightness settings)
* Broken button & keyboard backlight brightness adjustment (only on/off works, no variable brightness)

## Nightly build 20130822 - cm-10.1
* Latest cm10.1 changes
* Fixed ext2 & ext3 sd-ext mount issues
* Fix coconut compass (east bug)
* Fix camera preview (not stretched, no hacks anymore!)
* Camera panorama
* Face unlock, Hangouts, probably all camera apps fixed
* Updated kernel to 3.4.59
* Set default brightness to 10% (people who want lower can still change it in auto brightness settings)

## Nightly build 20130819 - cm-10.2
* Latest cm10.2 changes
* Updated kernel to 3.4.57
* Second alpha build
* Use AudioPolicyManager from ALSA (fix notification sounds)
* PMEM hack for improved sony camera libs compatibility
* Use old jb sdcard path (might avoid duplicate files in apps)
* Fix lockscreen shortcuts (cm patch)
* Enable scorpion build optimizations
* Superuser support on 4.3 (cm patch)
* Set default number of background apps to 10
* Dalvik optimization for low memory (~512mb) devices
* Improved wifi sleep
* Improved auto-brightness in low light
* New bootlogo
* Support for button & keyboard backlight brightness adjustment

## Nightly build 20130815 - cm-10.1
* Latest cm10.1 changes
* Updated kernel to 3.4.57
* LowMemoryKiller updates
* IO scheduler updates
* PMEM hack for improved sony camera libs compatibility
* Use old jb sdcard path (might avoid duplicate files in apps)
* Set default number of background apps to 10
* Dalvik optimization for low memory (~512mb) devices
* Improved wifi sleep
* Improved auto-brightness in low light

## Nightly build 20130809 (shufuking) - cm-10.2
* Latest cm10.2 changes
* First alpha build

## Nightly build 20130801 - cm-10.1
* Latest cm10.1 changes
* Updated kernel to 3.4.55
* More SELinux changes (still disabled)
* Recovery: Update wipe data option confirmation
* Recovery: Add sdparted option to partition in ext4 fstype
* Power management updates

## Nightly build 20130722 - cm-10.1
* Latest cm10.1 features
* Auto detect sdcard fstype & partition in recovery
* Initial SELinux policy
* liblights: don't apply gamma curve to backlight
* Update auto brightness levels
* Lowmemorykiller: revert fuji update, revert nAa 3.0.31 lmk, use plain CAF 3.4 lmk
* recovery: Add power off & reboot to bootloader mode in advanced menu

## Nightly build 20130719 (shufuking) - cm-10.1
* Latest cm10.1 features
* Wifi updates
* Update charger drivers (part 3 - bq24185)
* Fixed cLock hdpi layout
* Updated kernel to 3.4.53

## Nightly build 20130717 (shufuking) - cm-10.1
* Latest cm10.1 features
* Allow lowest brightness possible
* Update charger drivers (part 2 - msm usb changes, battery_chargalg & semc charger arch)

## Nightly build 20130714 (shufuking) - cm-10.1
* Latest cm10.1 features
* Lower minimum brightness
* Update charger drivers (part 1 - bq27520)
* Enable SELINUX support in kernel

## Nightly build 20130711 (shufuking) - cm-10.1
* Latest cm10.1 features
* Wifi built from hardware/ti/wlan
* Cleanup device sources

## Nightly build 20130630 - cm-10.1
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

## Build 20130617 - cm-10.1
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

## Build 20130604-05 - cm-10.1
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

## Kernel 20130516 - cm-10.1
* Fix offline charging & probably all charging problems.
* Disable wifi undervolt to investigate the wifi drops avoiding possible problems caused by undervolting.

## Build 20130515 - cm-10.1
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

## _Test_ kernel 20130506 - cm-10.1
* Partial bootlogo fix
* Changes in ondemand & interactive governors (possible fix for stuck max frequency & battery drain)
* Disabled wifi undervolt (possible fix of drops & random reboots when using wifi)

## Build 20130502-03 - cm-10.1
* Latest cm10.1 features
* Latest nAa kernel merges
* Increased pmem to avoid reboots
* First build for urushi/coconut/satsuma
* Initial bluetooth support

## _Test_ Build 20130427 - cm-10.1
* Latest cm10.1 features
* First hallon build with nAa 3.0.8 kernel
* Testing some audio changes (incall & voice search)
* Testing gps improvements
* Added ROW io-scheduler
* Video & audio recording
* Added SIO io-scheduler
* Added smartass2 & smartassH3 governors
* Testing notification light options soft reboot fix (cm10.1 upstream merge)

## _Test_ Build 20130424 - cm-10.1
* latest cm10.1 features
* latest changes from FXP cm10
* first haida build with nAa 3.0.8 kernel
* integrate GooManager for updates

## Build 20130415-16 - cm-10.1
* latest cm10.1 features
* latest changes from FXP cm10
* testing kernel changes to fix random reboots
* first smultron/mango/haida build

## Build 20130409 - cm-10.1
* latest cm10.1 features
* latest changes from FXP cm10
* first hallon build