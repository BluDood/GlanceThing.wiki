## Introduction
The CarThing does not ship with open shell access (for obvious reasons), so to gain full access to the CarThing you'll have to flash it with a custom operating system. For this, we'll be using [`superbird-tool`](https://github.com/thinglabsoss/superbird-tool).

Note: If you have used the DeskThing project before, you may already have the right software installed. You can attempt to continue on with the GlanceThing setup, it will check if the current software environment looks good.

## Downloading Python and `superbird-tool`
You'll need at least Python 3 for this, if you do not already have it, go to [python.org](https://www.python.org/downloads/) and download the latest release (3.13.0 as of writing this).

After you have downloaded Python, you can clone the GitHub repository which includes all the tools needed:
```bash
git clone https://github.com/thinglabsoss/superbird-tool.git
```
Now, you can read how to install `superbird-tool` on Windows / Mac / Linux [here](https://github.com/thinglabsoss/superbird-tool?tab=readme-ov-file#supported-platforms). While GlanceThing only supports Windows (for now), `superbird-tool` is known to not be as stable on Windows, and could cause some issues. Therefore, if you have a Mac or Linux computer handy, you may want to use that to flash the CarThing.

Notably, Windows needs a driver to communicate with CarThing, which you can get by using [Zadig](https://zadig.akeo.ie/).

## Downloading the correct image and extracting it
In [this Mega folder](https://mega.nz/folder/NxNXQCaT#-n1zkoXsJuw-5rQ-ZYzRJw/folder/Zt0QFRTR), there are a couple CarThing images to choose from. The recommended image currently is 8.4.4_adb_enabled-new.tar.xz, which (most importantly) enables ADB. This will expose the shell and some other useful utilities. However, the stock Spotify software will still be present, so you can use it as you would a stock device.
Download the image, and extract it to a folder. The folder structure should look like this:
```
8.4.4_adb_enabled-new/
  boot_a.dump
  boot_b.dump
  bootloader.dump
  ...
```
Make note of the path to the extracted folder.

## Using `superbird-tool` to flash the CarThing
You should currently be in the same folder as superbird-tool. This means that the tool `superbird-tool.py` should be in the current directory.

1. Plug your CarThing into your computer. Wait for it to boot, and then run:
   ```bash
   python superbird_tool.py --find_device
   ```
   Make sure the CarThing shows up.
2. Unplug your CarThing from your computer again, and while holding button 1 and 4 (seen from the left), plug the CarThing back into your computer.
   The CarThing should now stay at a black screen. Run `python superbird_tool.py --find_device` again, and make sure it shows up now as well.
3. Enter USB Burn Mode by running the following command:
   ```bash
   python superbird_tool.py --burn_mode
   ```
4. Now you are able to flash the CarThing. Type the following command:
   ```bash
   python superbird_tool.py --restore_device <path>
   ```
   replacing `<path>` with the path to the extracted folder you noted before.
5. Make sure the command doesn't exit with an error, but tells you that the flash succeeded and that you can unplug the device.
   Unplug the CarThing and plug it back in, and it should boot as normal.
6. Download and install the [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools), and make sure the `adb` command works.
7. Run the following command to see if your device is connected:
   ```bash
   adb devices
   ```
   Assuming you have no Android devices connected, you should see the CarThing show up here. It should show as "device".
You have now completed the flash of the CarThing! You can now continue on with the GlanceThing setup.