## Printer details

* Model: HP Laser 107a
* Product number: 4ZB77A
* Purchase location: OfficeMate, Ekkamai, Bangkok
* Purchase date: Approximately November 2024
* Warranty: Valid until April 2027
* Usage: Approximately 200–250 printed pages
* Original box and purchase receipt: Not available

## Main problem

The printer does not print normally from Windows 11.

Initially:

* Power button blinked.
* Printer made no noise or movement.
* Windows reported the printer as Offline.

## Troubleshooting already performed

* Power disconnected for 60 seconds and restarted several times.
* Paper removed and reloaded.
* Paper path inspected for jams and scraps.
* Toner cartridge removed and reinstalled.
* Protective toner packaging removed.
* Top cover checked and confirmed to close with a clicking sound.
* USB cable disconnected and printer reconnected to Windows.
* Windows printer reinstalled.
* Print queue cleared.
* No visible paper jam was found.

## Printer diagnostic errors

Internal configuration reports show:

```
C2-1410	Toner not installed
M2-1110	Jam inside of machine
S2-4110	Door open
The M2-1110 error appears three times in the report.
```

## Additional observations

* The printer successfully prints its internal configuration reports (two pages).
Removing the toner cartridge causes both orange indicator lights to blink.
Reinstalling the cartridge eventually clears the lower orange toner light.
The upper orange warning light also clears temporarily.
However, the diagnostic reports continue to show the three errors.

## Milestone

The printer prints normally from another Windows 11 Home installation.

## Conclusion

This is most likely a software driver issue; try to reinstall the drivers.

## Possible solution

### 1. Disconnect the printer
- Turn off the HP Laser 107a.
- Disconnect its USB cable from the PC.

### 2. Remove the printer
1. Open **Settings → Bluetooth & devices → Printers & scanners**.
2. Select HP Laser 107a.
3. Click **Remove**.

### 3. Uninstall all HP printer software
1. Press `Win + R`.
2. Enter `printui.exe /s /t2`.
3. Open the **Drivers** tab.
4. Remove all HP Laser 107a / HP Laser 107 series drivers.
5. Choose **Remove driver and driver package** if available.

### 4. Clean the print spooler
1. Press `Win + R`, enter `services.msc`.
2. Stop **Print Spooler**.
3. Open:
   `C:\Windows\System32\spool\PRINTERS`
4. Delete all files inside this folder.
5. Restart **Print Spooler**.

If it doesn't work, restart Windows, then do it.

### 5. Restart Windows
Perform a full Windows restart.

### 6. Install the latest official HP driver
- Visit [HP Official Driver Download](https://support.hp.com/drivers).
- Search for **HP Laser 107a (4ZB77A)**.
- Download and install the appropriate Windows 11 driver/software.
- Follow the installer instructions. Connect the USB cable only when requested.

### 7. Test
Print a Windows test page.

**Important:** Since your printer works normally with another Windows 11 installation, this clean reinstall is a sensible next step. The internal diagnostic errors do not necessarily indicate a hardware failure.
