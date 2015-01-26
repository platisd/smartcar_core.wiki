# Example sketches

## Introduction
Here some typical cases of the library usage will be demonstrated. Feel free to use and adjust them at your own will. These examples are also included in the Smartcar Core library, under the /examples folder.

## Examples
* [Basic Bluetooth control](#basic-bluetooth-control)
* [Basic automated movements](#basic-automated-movements)

###Basic Bluetooth control
In this example, we manually control the car, which we have initialized and named `bob` through an inexpensive Bluetooth module connected to pins 50 and 51. The commands are only one character long, thus no iteration over the Bluetooth data is necessary when they are available. The SoftwareSerial connection is initialized in the `void setup()` function and then in the `void loop()` we just keep checking for available input with the `void handleInput()` and act accordingly.

```arduino
#include <AFMotor.h>
#include <Wire.h>
#include <Smartcar.h>
#include <SoftwareSerial.h>


SoftwareSerial bluetooth(50,51); // RX, TX
// Only pins: 10, 11, 12, 13,  50, 51, 52, 53,  62, 63, 64, 65, 66, 67, 68, 69 will only work for SoftwareSerial on Arduino Mega!
Smartcar bob;

void setup() {
  bluetooth.begin(9600);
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
    case 'z': //turn back left
      bob.turnBackLeft();
      break;
    case 'x': //turn back right
      bob.turnBackRight();
      break;
    case 'p': //turn front left
      bob.turnFrontLeft();
      break;
    case 'k': //turn front right
      bob.turnFrontRight();
      break;
    case 'q': //go forward and backward
      bob.goForward(100);
      bob.goBackward(50);
      bob.goForward(1);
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

Smartcar elsa;

void setup() {
    elsa.goForward(60);
    elsa.rotateClockwise(90);
    elsa.goForward(60);
    rotateCounterClockwise(90);
    elsa.goBackward(60);
    rotateCounterClockwise(90);
    elsa.goForward(60);
    rotateCounterClockwise(270);
}

void loop() {
}

```