# Installing with a Windows based computer

</br>

This guide explains step by step how to program your M5Stack with the M5Burner utility (Arduino not required).

</br>

## Install the M5Stack USB driver

</br>

#### If your computer runs Windows 10

- Go here: https://docs.m5stack.com/#/en/arduino/arduino_development and download the driver.

[[/images/InstallPC02.png|ALT TEXT]]
</br>

#### If you’re running an older version of Windows

- Go to of SiLabs https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers and choose the version matching your operating system.

[[/images/InstallPC01.png|ALT TEXT]]

</br>

In the Downloads folder, extract the .zip file

Open the extracted folder and run the installer for the correct platform type of the driver.

Next, Accept, Next, Finish.

[[/images/InstallPC03.png|ALT TEXT]]

</br>

Connect your M5Stack device and wait a moment to make sure your computer recognized it.

NB: *If you have previous versions of SiLabs drivers you might need to remove them in order to see the M5Stack serial port.*

</br>

## Download the latest release

Open this link in a new tab [https://github.com/mlukasek/M5_NightscoutMon/releases](https://github.com/mlukasek/M5_NightscoutMon/releases)

Select the .zip file matching your device (Core or Core2) and download it:
***Note:*** *take the latest release and not the one from the example below*

[[/images/InstallPC04.png|ALT TEXT]]

</br>

From the Downloads folder, extract the .zip file to `C:\`

**You can extract it wherever you want, but avoid a path name with spaces inside.**

[[/images/InstallPC05.png|ALT TEXT]]

</br>

Click Extract

[[/images/InstallPC06.png|ALT TEXT]]

</br>

## Program the M5Stack

Open the device manager and check:

1. M5Stack is there
2. Which COM port it uses

[[/images/InstallPC07.png|ALT TEXT]]

From the folder `C:\M5Burner_NightscoutMon-master` (or the other folder you selected when extracting the .zip file) run the program `M5Burner.exe`

[[/images/InstallPC08.png|ALT TEXT]]

</br>

If your computer uses Windows Defender you will need to authorize it to run.

[[/images/InstallPC09.png|ALT TEXT]]

This program was provided directly from M5Stack (Shenzhen Mingzhan Information Technology Co., Ltd.) with authorization to redistribute. We consider it as safe to run.

</br>

The application opens, select your COM port, make baudrate 921600 and select the M5_NightscoutMon firmware.

*Note: I removed the COM number to avoid confusion since it might be different.*

[[/images/InstallPC10.png|ALT TEXT]]

</br>

Click `Erase`, you should see messages in the window.

If you don't see error messages but the operation doesn't seem to complete, skip this step.

[[/images/InstallPC11.png|ALT TEXT]]

</br>

Click `Burn` 

[[/images/InstallPC12.png|ALT TEXT]]

</br>

Congratulations, you programmed your M5Stack.

</br>

Continue with the setup [here](./Setup).