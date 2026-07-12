# Installing with a Android smartphone

</br>

This guide explains step by step how to program your M5Stack with an ESP32 app (Arduino not required).

You will need an USB to USB cable to program the device, recent smartphones are USB-C but check the right type of connector on the phone side. Older phones might not support the app below: try to install it before buying the cable.

[[/images/InstallAP01.png|ALT TEXT]]

Plug your M5Stack device so that it will charge, do it now whilst you prepare the rest. It will boot up with the diagnostics firmware, or the previous version of the NightscoutMon firmware, leave it like that.

</br>

## Download the M5Stack_NightscoutMon firmware

Browse the repo starting from **[here](https://github.com/psonnera/M5_NightscoutMon/tree/master/Binaries)**.

Tap the folder matching your M5Stack device:

- If you have an old M5Stack Core Basic (model prior to May 2020) -> Select **Basic_4MB**.
- If you have a newer M5Stack Core or a Core 2 model -> Select **ESP32_16MB**.
- If you have an M5Stack Core 3 model -> Select **CoreS3**.

[[/images/InstallAP02.png|ALT TEXT]]

</br>

You will then need to download three different files matching your device:

[[/images/InstallAP03.png|ALT TEXT]]

</br>

1. Select them one by one, first **M5_NightscoutMon.ino.bin**

2. Tap the three dots menu on the right
3. then Download.

[[/images/InstallAP04.png|ALT TEXT]]

</br>

4. Wait until completion.
5. Tap back once to return to the previous view.
6. Select the second file: **M5_NightscoutMon.ino.bootloader.bin**
7. and download it.

[[/images/InstallAP05.png|ALT TEXT]]

</br>

Same sequence to download the third and last file: **M5_NightscoutMon.ino.partitions.bin**

If you want to verify you have all the necessary files, you can check in your phone memory, in the Downloads folder:

[[/images/InstallAP06.png|ALT TEXT]]

</br>

## Program the M5Stack with ESP32_Flasher

Install [Eric Parisot](https://github.com/Eparisot)'s app from the play store: [ESP32_Flasher](https://play.google.com/store/apps/details?id=com.esp_flash.esp_flash_app).

</br>

### Select the firmware files

Open the app and verify settings, then select the files:

1. Check **Selected Chip** is **ESP32** (that's default)
2. Change the **BaudRate** to **921600**
3. Write the same **offset** in the first box **0x1000** (zero, letter x, followed by 4 zeros) as what is displayed is only an indication
4. Select file

[[/images/InstallAP07.png|ALT TEXT]]

</br>

Go to your download folder with the file browser menu.

[[/images/InstallAP08.png|ALT TEXT]]

Select details to be able to understand if you pick the right file!

[[/images/InstallAP09.png|ALT TEXT]]

The first file to select is the bootloader: **M5_NightscoutMon.ino.bootloader.bin**

[[/images/InstallAP10.png|ALT TEXT]]

One done, click **+** to add another line.

[[/images/InstallAP10b.png|ALT TEXT]]

1. On the new line, write down the **offset**, as suggested: **0x8000**
2. Click the file selection button

[[/images/InstallAP11a.png|ALT TEXT]]

Select the partition file: **M5_NightscoutMon.ino.partitions.bin**

[[/images/InstallAP11.png|ALT TEXT]]

Add another line with **+**

- On the new line, write down the **offset**, as suggested: **0x10000** (zero, x, 5 zeros)
- Click the file selection button

[[/images/InstallAP12a.png|ALT TEXT]]

Select the firmware file: **M5_NightscoutMon.ino.bin** (it's the biggest one)

[[/images/InstallAP12.png|ALT TEXT]]

</br>

### Program the M5Stack device

Everything set correctly? Attach the USB cable and the M5Stack device directly to your phone (it should be charged by now).

Use the USB-C to USB-C cable, or one matching your phone USB plug.

Tap **FLASH**.

[[/images/InstallAP13.png|ALT TEXT]]

</br>

If this is the first time you use the app, you will need to authorize the connection.

[[/images/InstallAP14.png|ALT TEXT]]

</br>

If you didn't copy correctly the values in the **offset** fields, you'll have to do that now.

[[/images/InstallAP15.png|ALT TEXT]]

</br>

Wait until programming finishes, don't unplug the device

[[/images/InstallAP16.png|ALT TEXT]]

</br>

The M5Stack device will reboot.

Congratulations, you programmed your M5Stack.

</br>

Continue with the setup [here](./Setup).