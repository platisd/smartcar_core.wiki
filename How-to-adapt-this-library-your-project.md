## Introduction
This library was developed in order to be used within the context of a specific university course, in a very specific hardware platform, the *Smartcar*. The Smartcar that uses this library, was given to the undergraduate students students, as a finished product, so they can increase its functionality and business value. In other words they were not given a library and tasked to adapt it to their specific platform, something like this would be out of the learning goals of the course, therefore deployability was not a major design driver. Nonetheless, it should be relatively easy to adapt this library to other systems, especially if they are Arduino based and utilize the Adafruit Motor Shield (v.1). Below the hardware and software specific aspects of the library will be analyzed, along with suggestions on how to adapt it to your own project. A good practice in API design is to hide implementation details from the eyes of the user, so in the best case scenario, the changes you have made to the library, should not affect the way it is used, so the API will ideally remain the same.

##Contents
* [Hardware components used](#hardware-components-used)
* [Software dependencies](#software-dependencies)
* [What to change](#what-to-change)

###Hardware components used
* **Arduino**

The most major dependency of his library is on the Arduino development board. More specifically on an *Arduino Mega 2560* that is pin-compatible with the most mainstream motor shields while providing additional pins for the user to utilize and are not occupied by the motor shield. The library should work in most Arduino models as long as there are enough pins. It is out of the context of this wiki to expand on how it could be adapted to other platforms.

* **Motor shield**

The library in its current state, is assuming that an Adafruit Motor Shield (v.1) is attached to an Arduino Mega and therefore uses the [Adafruit Motor shield library](https://github.com/platisd/Adafruit-Motor-Shield-library) to control the motors. Other shields or just plain h-bridges could be used, however that would require the re-implementation of the various private methods that control the motors of the car, namely the `void setLeftDirectionAndSpeed(int direction, int speed)` and `void setRightDirectionAndSpeed(int direction, int speed)` as well as the constants `FORWARD`, `BACKWARD` and `RELEASE` to be declared.

* **Gyroscope**

The library at the moment, uses the [L3G4200](http://www.st.com/web/en/resource/technical/document/datasheet/CD00265057.pdf) gyroscope that is connected through the I2C ports. Any I2C gyroscope could be used, theoretically the same way, however some specific constants regarding the sensor's sensitivity and sampling rate, that will be mentioned below, will have to be changed. Moreover, if a non I2C gyroscope is deployed, then the `int getGyroValues()`, `int setupL3G4200D(int scale)`, `int readRegister(int deviceAddress, byte address)` ,`void writeRegister(int deviceAddress, byte address, byte val)` private methods will have to be changed.

* **Speed encoder**

The library uses a cheap, simple yet efficient speed encoder that just sends pulses to an interrupt pin. It uses the [LM393](http://www.onsemi.com/pub_link/Collateral/LM393-D.PDF) *Low Offset Voltage Dual Comparator*. All hall sensor speed encoders that operate similarly should be compatible. The only thing that could change is the `PULSES_PER_CENTIMETER` constant, which not only depends on the speed encoder itself but on the vehicle too. 

###Software dependencies
An effort was made to keep the external software dependencies as low as possible. Currently, the Smartcar Core, depends on the Adafruit Motor shield library to control the motors and the Wire library to communicate with the gyroscope. It possible for both of these dependencies to be eliminated, if the pins attached to the motor shield are controlled directly, an h-bridge is used or a gyroscope that does not use the I2C ports is attached. In both of these cases however, the equivalent private methods will need to be re-implemented.

###What to change

* **Motor shield**

* **Gyroscope**

* **Speed encoder**
