# Getting started with the Rdot Electrochromic Display
This guide helps you getting started with the Rdot display by using an Arduino Uno microcontroller. All required components can be ordered from [rdotdisplays.com](rdotdisplays.com). 

## Required hardware
1. Arduino UNO with USB-cable
2. Rdot display
3. Rdot ECD driver Sheild for Arduino UNO


## Required software
1. Arduino IDE ([download here](https://www.arduino.cc/en/main/software))
2. Rdot Software Library, RDOT_ECD ([dowload here](https://github.com/rdotdisplays/RDOT_ECD))

## Connecting the Rdot display to the Arduino
1. Attach the shield on the Arduino
2. Insert the display into the connector on the ECD driver shield and make sure that the display electrodes are well aligned with the connector electrodes.

## Add the library to the Arduino IDE
1. Install and open Arduino IDE
2. Click "Sketch"/"Include Library"/"Add .ZIP Library..." in the main menu
3. Choose the RDOT_ECD_V2.1

## Upload your first code
1. Connect the Arduino to your computer with the USB cable
2. Create a new file in the Arduino IDE
3. Copy this code and replace the code in the file you just created

```
#include <RDOT_ECD.h>
int segments[7] = {2,3,4,5,6,7,8};      //The work-pins connected to the display electrodes
int com = 9;                            //The common-pin connected to the display common electrode 
RDOT_ECD ECD(com, segments, sizeof(segments), 120, 2000); //Creating the ECD object

void setup() {
  ECD.init();                           //Initalizing the display (removing content)
}

void loop() {
  bool states1[7] = {1,1,1,1,1,1,1};    //All segments on
  bool states2[7] = {0,0,0,0,0,0,0};    //All segments off
 
  ECD.set(states1);                     //Turn on all segments
  delay(10000);                         //Wait for ten seconds

  ECD.set(states2);                     //Turn on all segments
  delay(10000);                         //Wait for ten seconds
}
```

4. Click upload (the right arrow on the upper left in the Arduino IDE)
5. That's it! Your display should now turn on and off!

