## Introduction
Here some typical cases of the library usage will be demonstrated. Feel free to use and adjust them at your own will. These examples are also included in the Smartcar Core library, under the /examples folder.

## Examples
* [Bare Minimum](#bare-minimum)
* [Basic Bluetooth control](#basic-bluetooth-control)
* [Basic automated movements](#basic-automated-movements)

###Bare Minimum
This example illustrates the minimum code that the user needs, in order to start working with the Smartcar Core library. It is inspired by the [Arduino BareMinimum](http://arduino.cc/en/Tutorial/BareMinimum) sketch. In other words, you need _at least_ this code in order to use the library.

First you have to include the appropriate libraries, then instantiate a Smartcar (or just _name your Smartcar_, if you are not familiar with what _instantiating_ is). In our example it is called `simeon`. Then, in the `void setup()` you _initialize_ or to put it simply "start" your car, by typing your car's name and then `.begin();`. If you called your car `simeon` before, then `simeon.begin()`. Whatever you write in the `void setup()` function, will get executed *first* and *only once* every time the Arduino on your car boots up. Finally there is the `void loop()` where everything you include in there, will keep being executed as long as the Arduino on your car is turned on.

```arduino
#include <AFMotor.h>
#include <Smartcar.h>
#include <Wire.h>
#include <HMC5883L.h>

Smartcar simeon;

void setup(){
  simeon.begin();
  /* put your setup code here to run once */
}
void loop(){
  /* your main loop code here to run repeatedly */
}
```

###Basic Bluetooth control
In this example, we manually control the car, which we have initialized and named `bob` through an inexpensive Bluetooth module connected to pins 50 and 51. The commands are only one character long, thus no iteration over the Bluetooth data is necessary when they are available. The SoftwareSerial connection is initialized in the `void setup()` function and then in the `void loop()` we just keep checking for available input with the `void handleInput()` and act accordingly.

```arduino
#include <AFMotor.h>
#include <Smartcar.h>
#include <Wire.h>
#include <HMC5883L.h>
#include <SoftwareSerial.h>

SoftwareSerial bluetooth(50,51); // RX, TX
// Only pins: 10, 11, 12, 13,  50, 51, 52, 53,  62, 63, 64, 65, 66, 67, 68, 69 will only work for SoftwareSerial on Arduino Mega!
Smartcar bob;

void setup() {
  bluetooth.begin(9600);
  bob.begin();
}

void loop() {
  handleInput();  
}

void handleInput(){
  if (bluetooth.available()){
    char inChar = bluetooth.read();
    switch (inChar) {
    case 'l': //rotate counter-clockwise
      bob.rotateCounterClockwise();
      break;
    case 'r': //rotate clock-wise
      bob.rotateClockwise();
      break;
    case 'f': //go forward
      bob.goForward();
      break;
    case 'b': //go backward
      bob.goBackward();
      break;
    case 'z': //steer back left
      bob.steerBackLeft();
      break;
    case 'x': //steer back right
      bob.steerBackRight();
      break;
    case 'p': //steer front left
      bob.steerFrontLeft();
      break;
    case 'k': //steer front right
      bob.steerFrontRight();
      break;
    default: //if you receive something that you don't know, just stop
      bob.stop();
    }
  }  
}
```
###Basic automated movements
In this example the basic automated movements are illustrated, by a Smartcar instance which we call `elsa`, such as moving specified distances and rotating user defined angles. If everything works as expected, the Smartcar will travel around a 60 centimeter square and finish at its initial position.

```arduino
#include <AFMotor.h>
#include <Smartcar.h>
#include <Wire.h>
#include <HMC5883L.h>

Smartcar elsa;

void setup() {
    elsa.begin();
    elsa.goForward(60);
    elsa.rotateClockwise(90);
    elsa.goForward(60);
    elsa.rotateCounterClockwise(90);
    elsa.goBackward(60);
    elsa.rotateCounterClockwise(90);
    elsa.goForward(60);
    elsa.rotateCounterClockwise(270);
}

void loop() {
}
```