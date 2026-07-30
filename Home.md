# M5_NightscoutMon
## M5Stack Nightscout monitor



[[/images/ProgM503.png|ALT TEXT]]

</br>

## Getting started

You need an M5Stack device, like the **<u>Core Basic</u>** ESP32 IoT Development Kit.

You can buy it from the [vendor](https://m5stack.com/collections/m5-core), on [AliExpress](https://www.aliexpress.com/store/911661199) or online sellers like Amazon, RS Components, Reichelt, .... and it should cost less than 60€ - US$70 shipped (July 2026 prices).

Some more expensive devices like Core GRAY, GO, FIRE, Core2, CoreS3 / S3SE or M5Tough can also be used but **they don't add value**.

A low-cost alternative is the **Guition JC3248W535**, a 3.5" 320×480 touch display with the same ESP32-S3 chip as the CoreS3, sold on AliExpress for around 15€ - US$20. It has no buttons and no battery option, but works well as a permanently powered bedside or desk monitor. It can only be programmed with the [Web Flasher](../wiki/WebFlasher).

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

### "Easiest" install from your [web browser](../wiki/WebFlasher) — Chrome/Edge on any computer, and the only method for the Guition JC3248W535

### "Easy" install guide with [Windows](../wiki/Windows)

### Install guide with [Mac](../wiki/Mac)

</br>

### Setup with [SoftAP and web server](./Setup)

### See the latest features in [CHANGELOG](https://github.com/mlukasek/M5_NightscoutMon/blob/master/CHANGELOG.md)

### 