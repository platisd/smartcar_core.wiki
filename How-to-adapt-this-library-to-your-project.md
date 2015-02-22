## Introduction
This library was developed in order to be used within the context of a specific university course, in a very specific hardware platform, the *Smartcar*. The Smartcar that uses this library, was given to the undergraduate students, as a finished product that they should try το increase its functionality and business value. In other words they were not given a library and tasked to adapt it to their specific platform, something like this would be out of the learning goals of the course, therefore deployability was not a major design driver. Nonetheless, it should be relatively easy to adapt this library to other systems, especially if they are Arduino based and utilize the Adafruit Motor Shield (v.1). Below the hardware and software specific aspects of the library will be analyzed, along with suggestions on how to adapt it to your own project, by changing the `Smartcar.h` and `Smartcar.cpp` files. A good practice in API design is to hide implementation details from the eyes of the user, so in the best case scenario, the changes you have made to the library, should not affect the way it is used, so the API will ideally remain the same.

##Contents
* [Hardware components used](#hardware-components-used)
* [Software dependencies](#software-dependencies)
* [What to change](#what-to-change)

###Hardware components used
* **Arduino**

The most major dependency of his library is on the Arduino development board. More specifically on an *Arduino Mega 2560* that is pin-compatible with the most mainstream motor shields while providing additional pins for the user to utilize and are not occupied by the motor shield. The library should work in most Arduino models as long as there are enough pins. It is out of the context of this wiki to expand on how it could be adapted to other platforms.

* **Motor shield**

The library in its current state, is assuming that an Adafruit Motor Shield (v.1) is attached to an Arduino Mega and therefore uses the [Adafruit Motor shield library](https://github.com/platisd/Adafruit-Motor-Shield-library) to control the motors. Other shields or just plain h-bridges could be used, however that would require the re-implementation of the various methods that control the motors of the car, namely the `void setLeftMotorsDirection(int direction)`, `void setRightMotorsDirection(int direction)`, `void setLeftMotorsSpeed(int speed)` and `void setRightMotorsSpeed (int speed)` as well as the constants `FORWARD`, `BACKWARD` and `RELEASE` to be declared.

* **Gyroscope**

The library at the moment, uses the [L3G4200](http://www.st.com/web/en/resource/technical/document/datasheet/CD00265057.pdf) gyroscope that is connected through the I2C ports. Any I2C gyroscope could be used, theoretically the same way, however some specific constants regarding the sensor's sensitivity and sampling rate, that will be mentioned below, will have to be changed. Moreover, if a non I2C gyroscope is deployed, then the `int getGyroValues()`, `int setupL3G4200D(int scale)`, `int readRegister(int deviceAddress, byte address)` ,`void writeRegister(int deviceAddress, byte address, byte val)` private methods will have to be changed.

* **Speed encoder**

The library uses a cheap, simple yet efficient speed encoder that just sends pulses to an interrupt pin. The sensor utilizes the [LM393](http://www.onsemi.com/pub_link/Collateral/LM393-D.PDF) *Low Offset Voltage Dual Comparator*. All hall sensor speed encoders that operate similarly should be compatible. The only thing that *must* change are the `PULSES_PER_CENTIMETER` and `ODOMETER_PIN` constants, which not only depend on the speed encoder itself but on the vehicle setup too. 

###Software dependencies
An effort was made to keep the external software dependencies as low as possible. Currently, the Smartcar Core, depends on the Adafruit Motor shield library to control the motors and the Wire library to communicate with the gyroscope. It possible for both of these dependencies to be eliminated, if the pins attached to the motor shield are controlled directly, an h-bridge is used or a gyroscope that does not use the I2C ports is attached. In both of these cases however, the equivalent private methods will need to be re-implemented.

###What to change

* **Motor shield**

If you want to use a different way to control the motors, then you will have find a different way to represent the various motors, which are not declared as AF_DCmotor variables, that are initialized in the `Smartcar()` constructor. Next, you need to modify the `void setLeftMotorsDirection(int direction)`, `void setRightMotorsDirection(int direction)`, `void setLeftMotorsSpeed(int speed)` and `void setRightMotorsSpeed (int speed)` accordingly. That is because these functions utilize the Adafruit motor shield (v.1) library, to manage the speed and direction of the motors.

In the following example, the methods use the AF_DCmotor variables and methods such as run(int direction) and setSpeed(int speed) in order to provide the intended functionality.
```arduino
void Smartcar::setRightMotorsDirection(int direction){
	motorRight1.run(direction);
	motorRight2.run(direction);
}
void Smartcar::setLeftMotorsSpeed(int speed){
	motorLeft1.setSpeed(speed);
	motorLeft2.setSpeed(speed);
}
```
Finally, you will have to declare the constants `FORWARD`, `BACKWARD` and `RELEASE` again as integers of your choice.

* **Gyroscope**

If you are planning to use a different I2C gyroscope than the L3G4200, then you should first adjust (or remove) the following constants, in the `Smartcar.h` header file and see if it works.

```arduino
/* ====== Gyroscope (L3G4200D) constants ====== */
static const int GYRO_SAMPLING_RATE = 20;
#ifndef Smartcar_sensors_h
	static const int GYRO_OFFSET = 20;
	static const float GYRO_SENSITIVITY = 0.07;
	static const int GYRO_THRESHOLD = 12; //determined experimentally

	static const int CTRL_REG1 = 0x20;
	static const int CTRL_REG2 =  0x21;
	static const int CTRL_REG3 = 0x22;
	static const int CTRL_REG4 = 0x23;
	static const int CTRL_REG5 = 0x24;

	static const int L3G4200D_Address = 105; //gyroscope I2C address
#endif
```

That `#if` statements allow compatibility with the [Smartcar Sensors library](https://github.com/platisd/smartcar_sensors/), so if you are not planning to use sensors library, you can remove them. The `GYRO_THRESHOLD` constant is used to filter the noise that the L3G4200D gyroscope is producing, even when being still. If this does not work, then you are advised to use your own implementation, as you would if you would be using a non-I2C gyroscope (see below) and just use a method `int getGyroValues()` to get the current reading from the gyroscope, so to maintain compatibility with the rest of the library.

If you are planning to use a non-I2C gyroscope (SPI or analog) then you will have to re-implement the `int getGyroValues()` function that provides the gyroscope reading and therefore modify or remove the `int setupL3G4200D(int scale)`, `int readRegister(int deviceAddress, byte address)` ,`void writeRegister(int deviceAddress, byte address, byte val)` private methods.

* **Speed encoder**

Always adjust the ``PULSES_PER_CENTIMETER` constant, since the value in the library is specific to the Smartcar and its motors. Moreover, do not forget to update the appropriate _interrupt_ pin, in the `ODOMETER_PIN` constant of `Smartcar.h`, depending on your own connections.