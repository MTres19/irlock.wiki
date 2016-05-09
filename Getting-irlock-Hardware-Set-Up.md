## Setting up a framework
Make a structure for holding the various pieces together. I used sheet aluminum. You should arrange the items in a way that makes routing wires fairly easy. You will also need a way to attach one or more power supplies, like a USB battery pack for charging a phone.

## Connecting to the door
You will need a way to connect lock to the servo. If the knob of the lock is hollow from at the back, you can get bolts behind it and build out a connector to the servo arm from there. You also need to attach the framework to the door. I will be using neodymium magnets. You will also need a method of attaching the infrared sensor the exterior of the door.

## Wiring
The comments of the Arduino sketch explain the schematic, but for easier reference, I've put it into Fritzing. Download Fritzing (if you don't already have it) [here](http://fritzing.org), then download irlock.fzz from [here](https://raw.githubusercontent.com/MTres19/irlock/master/irlock.fzz) and open it.

### Wiring notes
* Make sure that the servo is supplied with enough power. (The Arduino's 5V pin is not enough.)
* Make sure that there is a common ground connection between the servo and the Arduino.
* Make sure that there aren't any short circuits if you're building on metal.
* Follow your OEM's pinouts for peripherals, not mine.
* You will have to experiment with different resistors and a transistor to power the IR LED if you are using it. My LG G4 currently has difficulty learning the IR code from the LED, since it is not bright enough.