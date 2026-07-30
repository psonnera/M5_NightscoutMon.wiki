# Installing from your web browser (Web Flasher)

</br>

> [!NOTE]
>
> This is the simplest installation method: nothing to download or install, it works from a web
> page. It is also the **only** installation method for the Guition JC3248W535 display (which
> M5Burner does not support).

</br>

The Web Flasher works with **Google Chrome** or **Microsoft Edge** on a desktop computer
(Windows, Mac or Linux). It does not work with Firefox or Safari, nor on phones and tablets —
for Android use the [Android](./Android) method instead.

</br>

## Check the USB driver

</br>

Connect your device to the computer with a USB **data** cable (some cables are charge-only and
will not work).

- **M5Stack Basic / Gray / Fire**: needs the CP2104 driver, also available from
  [SiLabs](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers).
- **M5Stack Core2 / Tough** (and most recent Basic units): needs the
  [CH9102 driver](https://docs.m5stack.com/en/download?id=usb%20driver).
- **M5Stack CoreS3 / S3SE** and **Guition JC3248W535**: no driver needed on Windows 10/11,
  Mac or Linux.

On Windows you can check in the device manager (right click on the Start button > Device
Manager) that a new **COM** port appears under **Ports (COM & LPT)** when you plug the device.
If it is already there, no driver is needed.

</br>

## Flash the firmware

</br>

1. Open the Web Flasher page: **https://psonnera.github.io/M5_NightscoutMon/Flasher/**

2. Find the row matching **your exact device model** — the page shows the firmware version that
   will be installed. Read the warning on the page: picking the wrong model (for example the
   16 MB firmware on an old 4 MB Basic) will not work.

3. Click **Install** on that row.

4. A popup lists the serial ports of your computer. Select your device's port and click
   **Connect**.

5. On a first installation, choose the option to **erase the device** (this clears any previous
   settings). When re-flashing later you can keep the settings.

6. Confirm and wait — flashing takes a minute or two. Do not unplug the device.

7. The device restarts with M5_NightscoutMon installed.

</br>

*Troubleshooting: if no serial port appears, check the driver (above) and try another USB cable
or port. On the CoreS3 hold the reset button ~3 seconds until the green LED lights, then retry.
On the Guition JC3248W535 hold the **BOOT** button while plugging in the cable, then retry. Close
any program that could be using the port (Arduino IDE, serial monitor, M5Burner).*

</br>

Congratulations, you programmed your device.

</br>

Continue with the setup [here](./Setup).
