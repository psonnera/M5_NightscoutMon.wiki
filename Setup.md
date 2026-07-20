# Initial setup

</br>

> [!NOTE] 
>
> Whenever you will need to return to the SoftAP menu (for example if the Wi-Fi information is wrong) follow this sequence:
>
> **Basic**
>
> - hold the left button pressed,
> - reset with the side red button
> - keep the left button pressed until the Wi-Fi pairing QR code shows-up.
>
> **Core2**
>
> - reset with the bottom left button
> - touch CONFIG (left button) during restart


</br>

When you first boot the programmed device it will start in [SoftAP](https://en.wikipedia.org/wiki/SoftAP) mode: your M5Stack will behave like if it is a Wi-Fi access point. It will be waiting for you to connect to it (at the web address [http://192.168.0.1](http://192.168.0.1)) with your phone or computer so that you can easily configure it to join your own Wi-Fi (home, work, tethering, ...).   
This state will be only necessary for a short time: once it will be connected to your own Wi-Fi, you will be able to access it from any device connected to that same Wi-Fi. 

</br>

Once programmed (with a recent version), your device will boot-up like this

[[/images/SetupM507.jpg|ALT TEXT]]

With your mobile phone (example below Android), follow the QR code link to join the M5Stack Wi-Fi network.

Since this network has no internet access, your phone may warn you about it - choose **Connect only this time** (or **Always connect** if you prefer).

[[/images/SetupM529.jpg|ALT TEXT]]

Wait until you phone connects to the M5Stack Wi-Fi.

[[/images/SetupM508.jpg|ALT TEXT]] [[/images/SetupM527.jpg|ALT TEXT]]

Navigate to **http://m5ns-xxxx.local** (be careful there is no 's' after http: **do not use** https), this is your own M5Stack web page. `xxxx` is 4 characters unique to your device (derived from its MAC address) so several devices on the same network never collide on the same address - it's shown as the Wi-Fi network name (SSID) on the SoftAP pairing screen above, and on the config QR-code page (press the right button to reach it).

You can find the same page navigating to **http://192.168.0.1**

[[/images/SetupM509.jpg|ALT TEXT]]

The M5Stack configuration web page will open.

[[/images/SetupM528.jpg|ALT TEXT]]

It is recommended that you setup only your Wi-Fi for now.

**Be patient when you click links**: the server is slow and needs some seconds to load the next page.

On the page that opened, scroll down to `WiFi Configuration` and select `edit`.

[[/images/SetupM512.png|ALT TEXT]]

1. Using the drop down list, select your Wi-Fi.
   If you need to set another Wi-Fi name, manually enter the SSID name.
2. Type the security key below.

3. Scroll down to the bottom, and then **Apply**.

[[/images/SetupM513.png|ALT TEXT]]

Wi-Fi changes will display. Wait until the device returns to the main menu then **Save Configuration to M5NS.INI**.

[[/images/SetupM514.png|ALT TEXT]]

Your device will restart and will boot connected to your Wi-Fi network.

</br>

# Setup with web server

</br>

Now that your M5Stack has been configured to connect to your Wi-Fi network, you can connect to it in order to complete or change its configuration (any time, with any device on the same network).

</br>

Plug your device or reset it (red button on the side), it should boot-up like this

[[/images/ProgM502.png|ALT TEXT]]

(If it remains like this you need to fix your Wi-Fi information that's probably wrong: reset with the side red button and keep the left button pressed until the Wi-Fi pairing screen shows-up and go back to [SoftAP](#setup-with-web-softap) to check your Wi-Fi credentials).

[[/images/SetupM510.png|ALT TEXT]]	

and display the graphic screen (fully configured or only Wi-Fi configured)

[[/images/ProgM503.png|ALT TEXT]] [[/images/SetupM511.png|ALT TEXT]]

</br>

You can now access it through its web server browsing to `http://m5ns-xxxx.local` (`xxxx` is the same 4-character unique suffix as during SoftAP setup, see above) if you're on the same network (i.e. the device you use to browse the M5Stack is on the same Wi-Fi you defined in M5NS.ini) and you didn't customize `device_name` in M5NS.ini.

If you can't connect, click the right button until reaching the configuration QR code page, which shows your device's exact `.local` name and IP address.

[[/images/ProgM504.png|ALT TEXT]]

</br>

You can use your mobile phone (camera), or use the IP address to access the web server (it will look like `https://192.168.1.199` but not necessarily these numbers).

Your M5Stack_NightscoutMon will display its web page.

</br>

# Edit your settings

Selecting the Edit and Change links allows you to change the values. Changes apply immediately in memory; press **Save configuration to M5NS.INI** at the top of the page to write them to the device's internal memory (and to the SD card too, if you started with one inserted).

[[/images/SetupM526.png|Config page overview]]

</br>

Some settings (the data source, device name, Wi-Fi networks, time zone/DST) only take effect after a restart. When one of these is pending, a red banner appears and the device restarts automatically the next time you Save.

[[/images/SetupM515.png|ALT TEXT]]

</br>

## Status

Read-only. Wi-Fi SSID, mDNS name (your device's `m5ns-xxxx.local` address), IP and MAC address, battery level, current time, sensor time (timestamp of the last received reading), last sensor value and trend direction.

[[/images/SetupM516.png|ALT TEXT]]

</br>

## Data source

Chooses where glucose data comes from - **only one source is ever active at a time**. Changing the source needs a restart to take effect (see the banner above).

[[/images/SetupM517.png|ALT TEXT]] [[/images/SetupM518.png|ALT TEXT]]

- **Nightscout**: shows **Nightscout URL** (edit: your site address, e.g. `sitename.herokuapp.com`, and **Security token**, left empty if your site isn't [secured](https://nightscout.github.io/nightscout/security/)) and **Filter only SGV values** (only request SGV-type entries from Nightscout).

  [[/images/SetupM519.png|ALT TEXT]]

- **Dexcom Share**: shows **Dexcom account** (edit: use the account that SHARES glucose data, not a follower account; stored on the device SD card / flash in plain text) and **Dexcom server** (US / Outside US / Japan - match the region of your Dexcom account).

  [[/images/SetupM520.png|ALT TEXT]]

- **LibreLinkUp**: shows **LibreLinkUp account** (edit: use a LibreLinkUp follower account, not the LibreView account itself; stored on the device SD card / flash in plain text) and **LibreLinkUp region** (leave at **Auto (detect)**, the default: the device logs in through LibreLinkUp's universal entry point and detects your region automatically).

  [[/images/SetupM530.png|ALT TEXT]]

</br>

## Display

Controls what's shown on screen and how.

[[/images/SetupM521.png|ALT TEXT]]

- **Display units**: mg/dL or mmol/L - applies to every glucose value shown, including the color thresholds and sound alarms below.
- **Default page**: which screen shows at startup; the device buttons cycle through the available pages.
- **Status line**: what the bottom info line shows - sensor info, button function icons, loop info + basal, or openaps info + basal.
- **Temperature units**: Celsius, Kelvin or Fahrenheit, for the optional temperature sensor add-on.

</br>

## Colors & thresholds

Glucose levels at which the on-screen number changes color: yellow below/above marks the warning band, red below/above marks out of range. Values are in the display units selected above.

[[/images/SetupM522.png|ALT TEXT]]

</br>

## Alarms & sounds

Sound alerts, all thresholds in the display units selected above.

[[/images/SetupM523.png|ALT TEXT]]

- **No-readings warning**: alert after this many minutes without a new reading.
- **Warning/Alarm sound below/above**: thresholds that trigger the warning or alarm tone.
- **Snooze timeout** / **Repeat alarm every**: how long a snooze lasts, and how often an unacknowledged alarm repeats.
- **Warning/Alarm sound volume**: independent volume per tone.

</br>

## WiFi & network

Holds your Wi-Fi networks (see [Initial setup](#initial-setup) above to configure them), plus **Device name** and an **Internal Web Server** enable/disable toggle. Disabling the web server makes this page unreachable until the next restart or setup mode.

</br>

## Hardware add-ons

Only relevant if you've wired the corresponding optional hardware - leave the defaults otherwise.

[[/images/SetupM524.png|ALT TEXT]]

- **LED strip**: mode, pin, LED count and brightness.
- **Vibration motor**: enable, pin and strength.
- **Micro Dot pHAT**: enable/disable.

</br>

## System & firmware

[[/images/SetupM525.png|ALT TEXT]]

- **Time offset** / **DST offset**: your time zone in seconds and daylight-saving offset (restart needed).
- **Restart at time**: daily automatic restart time, or `NORES` to never restart on a schedule.
- **Restart after N errors**: automatic restart once this many errors have been logged (0 = never).
- **Developer mode**: enable/disable.
- **Current firmware version** and **Check for update**: see [Update your firmware](#update-your-firmware) below.

</br>

## Update your firmware

Firmware updates are downloaded straight from the [M5_NightscoutMon GitHub repository](https://github.com/psonnera/M5_NightscoutMon) over HTTPS — there is no separate update server, and the device automatically picks the binary matching its own board.

Browse down to Application firmware and select **Check for update**.

If a new version is available you can select **click to update** and the device will automatically download and upgrade the firmware.

[[/images/SetupM503.png|ALT TEXT]]

</br>

Alternatively you can click the right button of the device until you reach the configuration page.

If an update is available, you will see UPDATE above the middle button. Click the button to update.

[[/images/SetupM531.jpg|Device configuration page showing the UPDATE label above the middle button]]

</br>

[[/images/SetupM504.png|ALT TEXT]]

</br>

Wait for completion, the device will automatically reboot when updated.

[[/images/SetupM505.jpg|ALT TEXT]]

</br>

## Reset your device settings

Browse to the following page (replacing `xxxx` with your device's own unique suffix). Internal memory settings will be cleared.

If you don't have an SD memory, you will need to run SoftAP to recover Wi-Fi connection.

</br>

## SD or not?

The device can be used with and without micro SD memory. The decision will be taken at reset time by M5NightscoutMon.

- If you reset and insert a micro SD it will use and save the configuration of the SD memory file M5NS.ini.  
- If you reset and don't have an SD memory in the device it will use the information saved in its own memory.

This allows you to quickly jump from one configuration to another.

You still can configure manually your SD memory as explained [here](./MicroSD), but we recommend using the SoftAP feature.

</br>

http://m5ns-xxxx.local/clearconfigflash