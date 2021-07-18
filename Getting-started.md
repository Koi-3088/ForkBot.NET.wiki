A few of the features in this fork requires to work (airplane toggle, faster link code entry and such). 

**To use USB-Botbase:**
1. Download [USB-Botbase from FishGuy6564's repo](https://github.com/fishguy6564/USB-Botbase) or a "hybrid" version from [mine (currently more up-to-date)](https://github.com/Koi-3088/sys-usb-botbase/releases/tag/1.8.5). This "hybrid" version comes with a config file which is set to "wifi" by default. Just change it to "USB".
2. Download and use [Zadig](http://www.unitrunker.com/zadig.html) to install the libusbK driver for your Switch.
3. Download and install [libusb filters](http://www.mediafire.com/file/wdx5lu4c37sm1cv/libusb-win32-devel-filter-1.2.6.0.exe/file).
4. Copy the contents of the extracted USB-Botbase folder to the root of your SD card.
5. Reboot to payload, boot back into Atmosphere. After a short while, the right JoyCon should blink blue. Once it does, connect your Switch via a USB cable to your computer. If there's no blinking light, go back to step #4.
6. Open Zadig, click on "Options" -> "List all devices".
7. Select "Nintendo Switch", choose libusbK, click "Replace/Reinstall". Your driver should now be libusbK instead of WinUSB.
8. Open the libusb filter wizard, click "Install a device filter", select your Switch.
9. Start Pokémon Sword/Shield.
10. On your computer open Device Manager, scroll down until you see "libusbK Devices", right click your device, select "Properties", make note of your USB port (without the leading zeroes). 

![](https://i.imgur.com/AWb4tbQ.png)

11. Run SysBot.exe, choose "USB" in the drop-down list, select a bot, enter your USB port in the "Port" field, click "Add", click "Start All".

Congratulations you now have the bot up and running!

Note: If running in USB mode, you *do not* need ldn_mitm. In fact, I would recommend **not** using ldn_mitm if exclusively using USB-Botbase.