## Overview
This method of using irlock allows use by a wider range of devices by making use of irplus's system for importing and exporting XML files. This implementation uses the Pronto HEX format for the IR code itself. You can copy and share the file with your family, like a house key.

## Getting Started
Connect the Arduino to your computer and open a serial monitor (See [Configuring irlock](https://github.com/MTres19/irlock/wiki/Configuring-irlock) for details on different serial monitors.

Press the **Prgm** button. If your computer is connected, press **Prgm** again. The Arduino will enter programming mode. _(Note: Future versions will support skipping programming.)_ You may keep your current password by re-entering it, so that already-calibrated phones will still work.

## Generating the file
After setting the lock position and password, the Arduino will ask if you would like to generate an irplus file. Type 'y' and hit enter. Several lines will appear in the serial monitor. Select the text beginning with '<irplus>' up to the point of '</irplus>'. Use Ctrl-C to copy the text.

## Saving the file
Open a text editor. Use Ctrl-V to paste the text into the text editor and save the file as `irlock.irplus`.

## Importing the file
Copy the file to your Android smartphone with the irplus app installed. Open the phone's file manager app, find the `irlock.irplus` and tap on it. You should be presented with the option to open the file in irplus. Do so. You should now be able to use the app to lock and unlock your door.