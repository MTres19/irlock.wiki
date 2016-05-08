## Background
There is an excellent source of information about IR protocols [here](http://www.sbprojects.com/knowledge/ir/index.php). It covers some basics and should explain a little bit for the background.

## IR Library
As noted in the README, this project uses Ken Shirriff's IRremote library. For some basic information on the functions of the library see [http://www.righto.com/2009/08/multi-protocol-infrared-remote-library.html](http://www.righto.com/2009/08/multi-protocol-infrared-remote-library.html). More details, especially about the Sony SIRC protocol, can be found [here](http://www.righto.com/2010/03/understanding-sony-ir-remote-codes-lirc.html).

## Use in irlock
irlock doesn't use much complex functionality of the library, at least not yet. It only decodes data in the loop() function and checks that the correct data was sent, toggles the lock status of the door, and then resumes receiving IR codes. It also sends the data through an IR LED so that phones can record that code.