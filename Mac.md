# Installing with an iOS based computer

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

## Setup the micro SD

### With your computer

Plug your memory to the PC either directly or through an adapter and verify it’s formatted FAT32.

</br>

Copy these two files from the project folder SD: `C:\Users\...\Downloads\M5_NightscoutMon-master\M5_NightscoutMon\SD` to the SD memory.

 ***Note: Don’t copy the folder: just these two files***

[[/images/InstallPC13.png|ALT TEXT]]

Open the M5SN.ini file with a text editor, like Notepad.

</br>

### With an Android phone

If you don't have a way to read it on your PC and you have an Android phone, insert it in your phone.

[[/images/InstallSD01.png|ALT TEXT]]

Install https://play.google.com/store/apps/details?id=com.rhmsoft.edit on your phone to edit the M5NS.ini file.

</br>

### Minimal setup

Once you've opened the M5NS.ini with a text editor, add your Nightscout site or Sugarmate json address here.

If your Nightscout site uses https (default) enter the name directly like in the example.

```
[config]
nightscout = yoursite.herokuapp.com
```

If your Nightscout site uses http include it:

```
nightscout = http://yoursite.herokuapp.com
```

**Only** if your Nightscout site is [secured](https://nightscout.github.io/nightscout/security/) add the following line:

```
token = your_security_token
```

If you're using a Sugarmate json add it like this:

```
nightscout = sugarmate.io/api/v1/XXXXXX/latest.json
```

Make sure the local web server is enabled, like this you'll continue the configuration with a browser later.

```
device_name = M5NS
disable_web_server = 0
```

Browse down the file to `[wlan1]`:

```
[wlan1]
ssid = ssid1
pass = pass1
```

Replace `ssid1` with your Wi-Fi network name.

Replace `pass1` with your Wi-Fi network password.

Save the file and exit the text editor.

</br>

Place the SD card in your M5Stack device. Don't miss the slot else it might fall inside the device and you'll have to open it to recover the memory...

[[/images/InstallSD02.png|ALT TEXT]]

</br>

Continue with the setup [here](./Setup).