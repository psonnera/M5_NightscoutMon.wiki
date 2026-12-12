# M5_NightscoutMon
## M5Stack Nightscout monitor



[[/images/ProgM503.png|ALT TEXT]]

</br>

## Getting started

You need an M5Stack device, like the **<u>Core Basic</u>** ESP32 IoT Development Kit.

You can buy it from the [vendor](https://m5stack.com/collections/m5-core), on [AliExpress](https://www.aliexpress.com/store/911661199) or online sellers like Amazon, RS Components, Reichelt, .... and it should cost less than 60€ - US$70 shipped (July 2026 prices).

Some more expensive devices like Core GRAY, GO, FIRE, Core2, CoreS3 / S3SE or M5Tough can also be used but **they don't add value**.

A low-cost alternative is the **Guition JC3248W535**, a 3.5" 320×480 touch display with the same ESP32-S3 chip as the CoreS3, sold on AliExpress for around 15€ - US$20. It has no buttons and no battery option, but works well as a permanently powered bedside or desk monitor. It can only be programmed with the [Web Flasher](../wiki/WebFlasher).

A firmware also exists for the **Waveshare ESP32-Touch-LCD-3.5**, a 3.5" 320×480 touch display on a classic ESP32 (16 MB flash, PSRAM) with a battery connector, charger and PWR/BOOT buttons, sold by Waveshare for around US$28 (plus shipping). It is installed from the [Web Flasher](../wiki/WebFlasher) and has been confirmed working on real hardware (August 2026). Feedback from owners of the board is still welcome.

Two **pocket-size 1.54" boards** (240×240 IPS screen, ESP32-S3 with 16 MB flash and 8 MB PSRAM, built-in speaker, battery charger and buttons) are also supported since December 2026: the **Waveshare ESP32-S3-LCD-1.54** (also sold as *ESP32-S3-Touch-LCD-1.54*, about US$20) and the **Spotpear ESP32-S3-LCD-1.54 "MUMA"** (AliExpress, about 15€ - US$17, often listed as a *"xiaozhi AI" N16R8* kit). The 320×240 interface is scaled down onto their square screen, the three M5Stack buttons are the bottom thirds of the touch screen (plus the physical keys), and they run on a battery. Install them from the [Web Flasher](../wiki/WebFlasher) or the [Android](../wiki/Android) app (pick the board in the drop-down). **These two firmwares are compiled but not yet validated on real hardware** — feedback from owners is very welcome. There is no microSD slot support on the Spotpear, and the Waveshare's slot is only used for a config file like on the M5Stack.

> **Not supported:** the cheap 1.54" **"Smart Weather Clock" cubes** sold on Walmart, Amazon and AliExpress (TAPDRA / Seort "Mini Clock" and similar). They contain an **ESP8266** with 4 MB flash and no buttons, which cannot run this firmware. If you own one, the open-source [GlucoCube](https://github.com/vortecguy/glucocube) project turns it into a Dexcom / Nightscout glucose display.

[[/images/Hardware01.png|ALT TEXT]]

</br>

You will need Wi-Fi or a smartphone allowing Wi-Fi tethering since internet access is mandatory.

You will need an Android phone (minimum Android version x, USB C recommended) with an USB-C to USB-C cable, or a computer (Windows preferred) to program the device.

</br>

A micro SD card is **optional** if you want to have different sets of settings, it doesn't need to have a large capacity. When booting the M5Stack with an SD memory it will use values from it, else it will use those in the device memory.
*Newer M5Stack Basic and Grey don't like SanDisk Ultra SD memories, try Kingston or some no-brand memories, 16Gb or even 8Gb (and less) are more than enough.*

</br>

If you don't want to keep your device permanently connected to and USB charger (having one is **mandatory** but any charger will do) you'll need to buy one ore more battery extensions. Verify battery packs are supported by your device. See [this](https://github.com/mlukasek/M5_NightscoutMon#battery) for normal battery lifetime.

[[/images/Hardware02.png|ALT TEXT]]

[[/images/Hardware04.png|ALT TEXT]]

</br>

The USB cable provided is very short, you might want to buy a longer one if you prefer to keep the device connected all the time. The cable is USB to USB-C.

[[/images/Hardware03.png|ALT TEXT]]

</br>

## How to program it

You need a computer to program your M5Stack.

</br>

### "Easy" install with your [Android](../wiki/Android) smartphone (recommended)

### "Easiest" install from your [web browser](../wiki/WebFlasher) — Chrome/Edge on any computer, and the only method for the Guition JC3248W535 and the Waveshare ESP32-Touch-LCD-3.5 (the 1.54" boards can also use the Android app)

### "Easy" install guide with [Windows](../wiki/Windows)

### Install guide with [Mac](../wiki/Mac)

### For developers: build the firmware from source with the [Arduino IDE](../wiki/ArduinoIDE)

</br>

### Setup with [SoftAP and web server](./Setup)

### See the latest features in [CHANGELOG](https://github.com/mlukasek/M5_NightscoutMon/blob/master/CHANGELOG.md)

</br>

## License and credits

M5_NightscoutMon is free software under the **[GNU GPL v3 (or later)](https://github.com/psonnera/M5_NightscoutMon/blob/master/LICENSE)** — Copyright (C) 2018-2023 Martin Lukasek, Copyright (C) 2021-2026 Patrick Sonnerat and contributors. It comes with no warranty of any kind.

It includes and adapts third-party code — IniFile by Steve Marple (LGPL v2.1), the IoT Icon Set by Artur Funk (GPL v3), DHT12 by Bobadas (public domain), M5Stack's SHT3X example code (MIT), font aliases from Bodmer's TFT_eSPI (FreeBSD), and the Dexcom Share / LibreLinkUp follower protocols adapted from [ktomy/nightscout-clock](https://github.com/ktomy/nightscout-clock) (LGPL v2.1) — and builds on the M5Unified/M5GFX (MIT), ArduinoJson (MIT), Adafruit NeoPixel (LGPL v3) and Arduino_GFX (BSD 2-Clause) libraries. The full list is in the repository's [License and credits](https://github.com/psonnera/M5_NightscoutMon#license-and-credits) section.

The [Web Flasher](../wiki/WebFlasher) uses [ESP Web Tools](https://esphome.github.io/esp-web-tools/) (Apache 2.0). The Android [M5Stack Loader](https://github.com/psonnera/M5StackLoader) app is a separate GPL-3.0 project with its own [third-party notices](https://github.com/psonnera/M5StackLoader/blob/master/THIRD-PARTY-NOTICES.md).

### 