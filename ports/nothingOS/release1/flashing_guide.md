# Flashing guide: Nothing OS for realme GT Neo 3T (RMX3371)

Use the recovery provided with this release. Pick **one** of the two methods below.

> **Formatting the phone erases everything on it** (apps, photos, files). Back up anything you
> want to keep before you start.

## Method 1: Flash from phone storage

1. Copy the ROM zip to your phone's storage. If you downloaded it on a PC, connect the phone with
   a USB cable and copy the zip to the phone first.
2. Reboot the phone to recovery.
3. In recovery, choose **Install**, select the ROM zip and confirm.
4. When it finishes, format the phone: **Wipe** → **Format Data**, then confirm.
5. Reboot.

## Method 2: ADB sideload

Needs a PC with ADB (Android platform tools) and a USB cable.

1. Reboot the phone to recovery.
2. In recovery, enable **ADB sideload** (usually under *Advanced* → *ADB Sideload*).
3. Connect the phone to the PC.
4. On the PC, open a terminal in the folder where the ROM zip is and run:

   ```
   adb sideload <romname>.zip
   ```

   Replace `<romname>` with the zip's file name. For example:

   ```
   adb sideload NothingOS_C5.0-261023-2146_RMX3371_20261209-2359_by-Amrut.zip
   ```

5. Wait until the PC shows the sideload is complete.
6. Format the phone: **Wipe** → **Format Data**, then confirm.
7. Reboot.

(If the phone fails to boot, switch to slot A and boot again: the ROM flashes itself to slot A. In recovery: **Reboot** → **Slot A**, then reboot.)
