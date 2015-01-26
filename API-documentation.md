# API documentation

## Introduction
Here you can find the Smartcar Core API documentation that will allow you to use the Smartcar Core library in order to easily control the Smartcar. You can find the various accessible API components as well as usage examples.

## Contents
* Dependencies
* API Components
    * Smartcar()
    * void goForward()
    * void goForward(int centimeters)
    * void goBackward()
    * void goBackward(int centimeters)
    * void turnFrontRight()
    * void turnFrontLeft()
    * void turnBackRight()
    * void turnBackLeft()
    * void rotateClockwise()
    * void rotateClockwise(int degrees)
    * void rotateCounterClockwise()
    * void rotateCounterClockwise(int degrees)
    * void stop()
    * void setLeftMotorsDirection(int direction)
    * void setRightMotorsDirection(int direction)
    * void setLeftMotorsSpeed(int speed)
    * void setRightMotorsSpeed (int speed)

## Dependencies
In order to start using the Smartcar Core library in your Arduino sketch, you have to include the Smartcar Core library as well as the Adafruit Motor Shield library. You do that in the standard C way, by using the `#include` statements like this:

    #include <AFMotor.h>
    #include <Smartcar.h>

These two lines have to be written by you every time if you want to use the library.

## API components
### Smartcar()
The constructor of a Smartcar instance. You have to instantiate a Smartcar in order to be able to control it. You should do this _before_ your `setup()` function in order for the instance variable to be globally accessible in your sketch.

**Example**

    Smartcar simeon;

### void goForward()
Drive the Smartcar forward at the default speed. Driving forward means that all motors are rotating towards the same direction at the same (default in this case) speed.

**Example**

    simeon.goForward();

### void goForward(int centimeters)
### void goBackward()
### void goBackward(int centimeters)
### void turnFrontRight()
### void turnFrontLeft()
### void turnBackRight()
### void turnBackLeft()
### void rotateClockwise()
### void rotateClockwise(int degrees)
### void rotateCounterClockwise()
### void rotateCounterClockwise(int degrees)
### void stop()
### void setLeftMotorsDirection(int direction)
### void setRightMotorsDirection(int direction)
### void setLeftMotorsSpeed(int speed)
### void setRightMotorsSpeed (int speed)