# RDOT_ECD - Arduino Library Documentation

### Include the library:
`#include <RDOT_ECD.h>`

### Create an instance of the ECD object:
`RDOT_ECD ECD(int common, int segments[], int number_of_segments, int counter_voltage, int switching_time);`

* common is the common electrode pin number
* segments is an array of all the segment pins
* number_of_segments is the total number of connected display segments
* counter_voltage is the voltage on the counter electrode, should be in the range 0-255, the resulting voltage will be 5*counter_voltage/255
* swiching_time is the number of milliseconds the switching cycle is active

### Initializing the display
`ECD.init();`

Removing all potential content on the display.

### Updating the display state.
`ECD.set(int state[]);`

Updates the display from one state.

`ECD.setNumber(int digit);`

Used to update the 7-segment display to a certain digit between 0 and 9. 

### Refresh the display
`ECD.refresh();`

Gives the display a refresh pulse to increase the contrast (normally used if the display hasn't been updated for 15 minutes or so). 