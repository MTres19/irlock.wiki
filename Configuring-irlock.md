## First Boot
When you first flash irlock or boot the Arduino, the following message may appear on the LCD:

![Press Prgm when connected to PC](https://0a356e2a285cb9b71d31d95411dfdfd33aa679a7.googledrive.com/host/0B_iE50uqUIIbbXprVHVJVDhwb0E)

If it does not, press the **Prgm** button. The message will appear. You can also press the **Prgm** button at any time to launch irlock configuration.

## Configuring the Arduino
If the Arduino is not connected to a computer, connect it. In the Arduino IDE, open the _Serial Monitor_, or use a standalone program such as PuTTY configured for Serial communication at 9600 baud.

When you have connected the Arduino and opened the Serial Monitor, press the **Prgm** button again. The following message will appear on the LCD:

![Follow cues in Serial Monitor](https://07f5a9757c636e7141e77badf9bfe185de6205fa.googledrive.com/host/0B_iE50uqUIIbdzdVbFlybTBaZzg)

In the Serial Monitor, you should see the message `Serial connection successfully established.` If not, check that the Arduino IDE or PuTTY is configured to connect to the correct ttyACMx or COMx port, that you are part of the `dialout` group (Linux only), and that the baud rate is set to 9600. Then, unplug and reconnect the Arduino, and repeat the steps above.

You will be prompted whether the door is in a locked position. Reply by sending a **lowercase** "y" for yes or "n" for no.

The Arduino will next ask for a password. The password **must** be three or more characters long. Most characters are allowed.

The Arduino will finally offer to generate a file for the irplus Android app. This is currently experimental and may not work. Simply reply with a lowercase "n" if you do not wish to use this functionality.

The Arduino then closes the Serial connection. Configuration is complete.