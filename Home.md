### Description

This arduino sketch tries to mimick the lighting of "Copter 14", a Bell 412 helicopter owned by the Los Angeles County Fire Dept.

Designed primarily for the Arduino Nano platform, should and could work on others, perhaps with minor modification.

### The circuit
* RC inputs on pin D2 and D3 (Interrupt pins)
    * D2 controls nav and strobe lights (assumes 3-way switch)
    * D3 controls flash lights (assumes 2-way switch)
* Beacon lights, three bright red leds that turn on for half a second, than remain quiet for about 2 seconds
* Flash lights, two high power warm white leds that turn on and off alternately, simulate incandescant filaments with a heatup and cooldown time
* Nav lights, four normal leds sharing a single channel that are pretty much either constantly on or off.
* Strobe lights, two high power bright white (almost blue) leds that flash a fraction of a second, then remain quiet for about 2 seconds.