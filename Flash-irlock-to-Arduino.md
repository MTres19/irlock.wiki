## Hardware Requirements
* At least ~2 KB RAM
* Serial/USB
* 12 I/O pins, excluding pins connected to serial

## Is your board supported?
Make sure your board has enough memory. Due to the number of libraries used in irlock, Arduinos based on the ATmega168, ATmega8, and ATtiny85 chips do not have enough memory. In addition, some Arduinos do not have enough pins. This eliminates Arduino Pros with ATmega168, Arduino Nano prior to Nano R3, Arduino Gemma, Arduino Lilypad USB, Arduino Lilypad with ATmega168 (possibly all Arduino Lilypads), Arduino Lilypad Simple, Arduino Lilypad Simple Snap, Arduino Robot, Arduino Esplora, Arduino Mini prior to Mini R5, Arduino Duemilanoves with ATmega168, Arduino Diecimila, Arduino NG (all variants, as far as I can tell), Arduino Extreme (all variants, as far as I can tell), Arduino USB (all variants, as far as I can tell), Arduino Bluetooths with ATmega168, and Arduino Serial (all variants, as far as I can tell). Additionally, other "Arduino-compatible" boards may lack the necessary hardware to support irlock.

## Getting the Arduino IDE
Download the Arduino IDE from [the Arduino website](https://www.arduino.cc/en/Main/Software).

## Install the IR Library
Download `Arduino-IRremote-dev.zip` from [here](https://github.com/z3t0/Arduino-IRremote/releases). Then open the Arduino IDE, go to Sketch > Include Library > Add .ZIP Library, and open `Arduino-IRremote-dev.zip`. If the Arduino IDE adds extra `#include` statements at the beginning of the code, remove them. (irlock already has them included.)

## Before you flash
Depending on your type of lock, the default values for lockedPosition and unlockedPosition may be incorrect. Modify the `#define lockedPosition` and `#define unlockedPosition` to suit your needs. You may need to test, modify, and reflash, too.

## Flash irlock to Arduino
Download an irlock release from [here](https://github.com/MTres19/irlock/releases). Open irlock.ino in the Arduino IDE, make sure your board is selected and attached to the correct ttyACMx or COMx port, and click "Upload." If all goes well, your Arduino will now be running irlock. Note that on Linux you must be part of the `dialout` group to communicate with the Arduino. (The IDE should offer to change this if need be.)

