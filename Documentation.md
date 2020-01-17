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

### Updating the display state
`ECD.setNumber(int digit);`

Used to update the 7-segment display to a digit between 0 and 9. 

`ECD.set(int state[]);`

If the display you are using isn't a seven segment display you might want to update the display segement by segment. ECD.set(int state[]) updates the display to a new state where each bool in state[] corresponds to one segment; 1 for dark segment and 0 for bright segment. For example:
```
bool new_state[7] = {1,0,1,0,1,0,1};    //Every second segment is dark and the others are bright.
ECD.set(new_state);
```

### Refresh the display
`ECD.refresh();`

Gives the display a refresh pulse to increase the contrast (normally used if the display hasn't been updated for 15 minutes or so). 