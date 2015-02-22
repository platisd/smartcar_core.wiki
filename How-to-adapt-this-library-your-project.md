## Introduction
This library was developed in order to be used within the context of a specific university course, in a very specific hardware platform, the *Smartcar*. The Smartcar that uses this library, was given to the undergraduate students students, as a finished product, so they can increase its functionality and business value. In other words they were not given a library and tasked to adapt it to their specific platform, something like this would be out of the learning goals of the course, therefore deployability was not a major design driver. Nonetheless, it should be relatively easy to adapt this library to other systems, especially if they are Arduino based and utilize the Adafruit Motor Shield (v.1). Below the hardware and software specific aspects of the library will be analyzed, along with suggestions on how to adapt it to your own project. A good practice in API design is to hide implementation details from the eyes of the user, so in the best case scenario, the changes you have made to the library, should not affect the way it is used, so the API will ideally remain the same.

##Contents
* [Hardware components used](#hardware-components-used)
* [Software dependencies](#software-dependencies)
* [What to change](#what-to-change)

###Hardware components used
* Arduino

* Adafruit Motor Shield v.1

* Gyroscope

* SHARP Infrared

* Hall sensor

###Software dependencies

###What to change