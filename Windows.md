# Installing with a Windows based computer

</br>

This guide explains step by step how to program your M5Stack with the M5Burner utility (Arduino not required).

</br>

## Install the M5Stack USB driver

</br>

If your computer runs Windows 10

- Go here: https://docs.m5stack.com/#/en/arduino/arduino_development and download the driver.

<img src="./images/installPC00.png" style="zoom:80%;" />

</br>

If you’re running an older version of Windows

- Go to of SiLabs https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers and choose the version matching your operating system.

<img src="./images/installPC01.png" style="zoom:80%;" />

</br>

In the Downloads folder, extract the .zip file

Open the extracted folder and run the installer for the correct platform type of the driver.

Next, Accept, Next, Finish.

<img src="./images/installPC03.png" style="zoom:80%;" />

</br>

NB: *If you have previous versions of SiLabs drivers you might need to remove them in order to see the M5Stack serial port.*

</br>

## Download the latest release

Open this link in a new tab [https://github.com/mlukasek/M5_NightscoutMon/releases](https://github.com/mlukasek/M5_NightscoutMon/releases)

Select the .zip file matching your device (Core or Core2) and download it:
***Note:*** *take the latest release and not the one from the example below*

<img src="./images/installPC04.png" style="zoom:80%;" />

</br>

From the Downloads folder, extract the .zip file to `C:\`

**You can extract it wherever you want, but avoid a path name with spaces inside.**

<img src="./images/installPC05.png" style="zoom:90%;" />

</br>

Click Extract

<img src="./images/installPC06.png" style="zoom:80%;" />

</br>

## Program the M5Stack

Open the device manager and check:

1. M5Stack is there
2. Which COM port it uses

<img src="./images/installPC07.png" style="zoom:80%;" />

From the folder `C:\M5Burner_NightscoutMon-master` (or the other folder you selected when extracting the .zip file) run the program `M5Burner.exe`

<img src="./images/installPC08.png" style="zoom:90%;" />

</br>

If your computer uses Windows Defender you will need to authorize it to run.

<img src="./images/installPC09.png" style="zoom:90%;" />

This program was provided directly from M5Stack (Shenzhen Mingzhan Information Technology Co., Ltd.) with authorization to redistribute. We consider it as safe to run.

</br>

The application opens, select your COM port, make baudrate 921600 and select the M5_NightscoutMon firmware.

*Note: I removed the COM number to avoid confusion since it might be different.*

<img src="./images/installPC10.png" style="zoom:90%;" />

</br>

Click `Erase`, you should see messages in the window.

If you don't see error messages but the operation doesn't seem to complete, skip this step.

<img src="./images/installPC11.png" style="zoom:90%;" />

</br>

Click `Burn` 

<img src="./images/installPC12.png" style="zoom:90%;" />

</br>

Congratulations, you programmed your M5Stack.

</br>

## Setup the micro SD

### With your computer

Plug your memory to the PC either directly or through an adapter and verify it’s formatted FAT32.

</br>

Copy these two files from the project folder SD: `C:\Users\...\Downloads\M5_NightscoutMon-master\M5_NightscoutMon\SD` to the SD memory.

 ***Note: Don’t copy the folder: just these two files***

<img src="./images/installPC13.png" style="zoom:90%;" />

Open the M5SN.ini file with a text editor, like Notepad.

</br>

### With an Android phone

If you don't have a way to read it on your PC and you have an Android phone, insert it in your phone.

<img src="./images/installSD01.png" style="zoom:90%;" />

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

<img src="C:/Data/50 - My Projects/mlukasek/M5_NightscoutMon.wiki/images/installSD02.png" style="zoom:80%;" />

</br>

Continue with the setup [here](./Setup.md).