# Installing with an iOS based computer

</br>

> [!WARNING]
>
> This documentation has not been updated recently and might not be usable.
>
> Anybody able to help is welcome to PR or create an [issue](https://github.com/psonnera/M5_NightscoutMon/issues).

</br>

This guide explains step by step how to program your M5Stack with the ESPTool utility (Arduino not required).

</br>

## Install the M5Stack USB driver

</br>

#### If your computer runs a recent iOS version

- Go here: https://docs.m5stack.com/#/en/arduino/arduino_development and download the driver.

[[/images/InstallMac01.png|ALT TEXT]]
</br>

#### If you’re running an older iOS version

- Go to of SiLabs https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers and choose the version matching your operating system.

[[/images/InstallMac02.png|ALT TEXT]]

</br>

Allow download and open finder to Downloads, folder Mac_OSX_VCP_Driver, double click the SiLabsUSBDriverDisk.dmg. The disk will extract on your desktop. Open it and run the installer.

[[/images/InstallMac03.png|ALT TEXT]]

</br>

Select Open

[[/images/InstallMac04.png|ALT TEXT]]

</br>

Click Continue, Continue, Agree to license…

[[/images/InstallMac05b.png|ALT TEXT]]

</br>

Continue, enter your password, Continue, Open Security Preferences

[[/images/InstallMac06.png|ALT TEXT]]

</br>

Unlock the panel (enter your password) and allow the driver, close Security & Privacy

[[/images/InstallMac07.png|ALT TEXT]]

</br>

Wait until the install completes and close.

[[/images/InstallMac08.png|ALT TEXT]]

</br>

Connect the M5Stack device to your computer.

</br>

## Install the ESPTool

</br>

#### Install Homebrew

Open a terminal, copy and paste: 

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

Enter your password when required, press RETURN to continue. It will take some time, be patient.

[[/images/InstallMac09.png|ALT TEXT]]

</br>

Then enter:

```
brew install esptool
```

[[/images/InstallMac10.png|ALT TEXT]]

</br>

Wait until the command completes.

[[/images/InstallMac11.png|ALT TEXT]]

</br>

Connect your M5Stack to an USB plug of your Mac and enter: 

```
esptool.py flash_id 
```

If your device is recognized correctly you will get the path of the serial port:

[[/images/InstallMac12.png|ALT TEXT]]

Take note of the port, in this case it is `/dev/cu.SLAB_USBtoUART` (yours might be different)

</br>

## Download the latest release

Open this link in a new tab [https://github.com/mlukasek/M5_NightscoutMon/releases](https://github.com/mlukasek/M5_NightscoutMon/releases)

Select the .zip file matching your device (Core or Core2) and download it:
***Note:*** *take the latest release and not the one from the example below*

Allow downloads on "github.com" if required.

[[/images/InstallPC04.png|ALT TEXT]]

</br>

Once completed open your Download folder and navigate to M5_NightscoutMon below firmwares, inside M5Burner_NightscoutMon

[[/images/InstallMac13.png|ALT TEXT]]

</br>

## Program the M5Stack

Right click on the firmware folder matching your device.

- If you have an old M5Stack Core Basic (model prior to May 2020) -> Select **Basic_4MB**.
- If you have a newer M5Stack Core or a Core 2 model -> Select **ESP32_16MB**.
- If you have an M5Stack Core 3 model -> Select **CoreS3**.

Select New terminal at folder.
A new terminal will open.

[[/images/InstallMac14.png|ALT TEXT]]

</br>

Copy and paste the following command verifying the port is identical to the one you noted before:

```
esptool.py --chip esp32 --port /dev/cu.SLAB_USBtoUART --baud 921600 --before default_reset --after hard_reset write_flash -z --flash_freq 40m 0x1000 bootloader_0x1000.bin 0x10000 M5_NightscoutMon.ino.bin 0x8000 M5_NightscoutMon.ino.partitions.bin
```

</br>

Wait until the command completes

[[/images/InstallMac15.png|ALT TEXT]]

</br>

Congratulations, you programmed your M5Stack.

</br>

Continue with the setup [here](./Setup).