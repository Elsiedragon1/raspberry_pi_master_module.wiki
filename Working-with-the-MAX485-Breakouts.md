# Notes on the MAX485 breakouts

The MAX485 breakouts have a 120R resistor (R7 on the breakout) between the A and B lines. These resistors are designed to terminate the bus, so they are only required at the ends of the bus. R7 should be removed from all modules except the one used in the RPi controller and the last client on the bus.

The MAX485 breakouts also have 2 20K reistors for 'failsafe' biasing. Connecting A to Vcc and B to GND. This helps maintain a stable signal when the bus isn't being driven. I found the builtin resistors to be insufficient so added additional 1K resistors from A to Vcc and B to GND, at the controller end of the bus. This stopped the false start-frames that were occuring during transmission and corrupting the modbus signal.
