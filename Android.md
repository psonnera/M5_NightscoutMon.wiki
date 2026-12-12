# Installing with a Android smartphone

</br>

This guide explains step by step how to program your M5Stack with the Android **M5Stack Loader** app (Computer not required).

The app also programs the **Waveshare ESP32-S3-LCD-1.54** and the **Spotpear ESP32-S3-LCD-1.54**: they have the same chip as the CoreS3, so the app shows a **Board** drop-down where you pick yours (the M5Stack is preselected). Plug these boards in with **BOOT** held so Android sees them. The Guition JC3248W535 and the Waveshare ESP32-Touch-LCD-3.5 appear in the same drop-down for their respective chips, but the [Web Flasher](./WebFlasher) remains the recommended method for them.

You will need a smartphone with and Android version at least 10, an USB-C to USB-C cable to program the device, recent smartphones are USB-C but check the right type of connector on the phone side. Older phones will not support the app below: try to install it before buying the cable.

Plug your M5Stack device to an USB charger so that it will charge, do it now whilst you prepare the rest. It will boot up with the diagnostics firmware, or the previous version of the NightscoutMon firmware, leave it like that.

</br>

## Install the M5Stack Loader app

Download and install **[M5Stack Loader](https://github.com/psonnera/M5StackLoader/releases)** from the releases page, while it awaits availability in the Google Play Store.

[[/images/LoaderAP01.png|ALT TEXT]]

</br>

## Connect the M5Stack

Plug your M5Stack into your phone with the USB cable.

</br>

When asked to choose an app for the USB device, select **M5Stack Loader**.

[[/images/LoaderAP05.png|ALT TEXT]]

</br>

Allow the app to access the USB device: tick **Always allow** if you don't usually connect other ESP32 devices to your smartphone, or else **Just once**, and tap **OK**.

[[/images/LoaderAP04.png|ALT TEXT]]

</br>

### Setup the loader app

The app will open and ask to access your device's location: this is required by Android so the app can list available Wi-Fi networks. Select **While using the app**.

[[/images/LoaderAP02.png|ALT TEXT]]

</br>

Tick **Set up Wi-Fi on the device** and enter your **Password**: the app will then write your Wi-Fi credentials to the device at the same time it flashes the firmware, so it joins your Wi-Fi automatically. Your credentials will not be saved or uploaded anywhere outside of your control.

*If you don't want to enter your Wi-Fi credentials into the app, leave this box unchecked: you'll use SoftAP to configure it*

[[/images/LoaderAP03.png|ALT TEXT]]

</br>

## Flash the firmware

The app detects your M5Stack model automatically and selects the matching firmware. Check the summary is correct, then tap **Flash firmware**.

If a **Board** drop-down is shown, several supported boards share this chip: leave the preselected M5Stack unless you plugged in one of the other boards listed above.

[[/images/LoaderAP06.png|ALT TEXT]]

</br>

Wait until programming finishes, don't unplug the device.

The first files will load slowly, it might seem stuck on 1% for 30 seconds or more.

[[/images/LoaderAP07.png|ALT TEXT]]

But when it starts downloading it's a matter of 10 seconds.

[[[/images/LoaderAP08.png|ALT TEXT]]

</br>

Once done, the device restarts. You can unplug it: it will join your Wi-Fi network automatically if you provided credentials.

[[/images/LoaderAP09.png|ALT TEXT]]

</br>

Congratulations, you programmed your M5Stack.

</br>

## Configure your device

Tap **Open device configuration** to jump straight to your device's web page. The app finds it automatically on your Wi-Fi network by its unique name (`m5ns-xxxx.local`, derived from the device's MAC address so it never gets mixed up with another M5Stack on the same network).

[[/images/LoaderAP10.png|ALT TEXT]]

Or continue with the setup guide [here](./Setup) to finish configuring your device.

</br>

## Troubleshooting

### Programming fails

Try another cable? The app self adjusts the data flow speed, this should not happen...

</br>

### Device screen is blank after programming

Yes, it can happen. No worries: try a second time.

It's very hard to damage an ESP32 device, most of the time reprogramming it will allow you to fully recover.

</br>

### Device doesn't join your Wi-Fi

Use the device's built-in **[SoftAP](./Setup#initial-setup)** access point to set it up.

</br>

### Failing to access the configuration window

If **Open device configuration** or `http://m5ns-xxxx.local` doesn't work, first check whether the device actually joined your Wi-Fi:

- If the device is still showing a Wi-Fi pairing / QR code screen, it never joined your network — your SSID or password was likely wrong. Re-flash with the correct credentials, or leave **Set up Wi-Fi on the device** unchecked and configure Wi-Fi manually through **[SoftAP](./Setup#initial-setup)**.
- If the device did join your Wi-Fi, press the device's **right button** repeatedly until you reach its **configuration QR code page**, then scan it with your phone (or read the IP address shown) to open the configuration page directly. This page is also shown in the [Setup guide](./Setup#setup-with-web-server).

</br>

Continue with the setup [here](./Setup).
