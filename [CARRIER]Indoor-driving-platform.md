#IDP (Indoor Driving Platform)
_codename: INDRPLTF_
[Trello Link](https://trello.com/c/LgQmqt7q/203-indrpltf-indoor-driving-platform)

## Description
A platform that can drive forward, backward and rotate.

## Requirements

- max load 500kg.
- max speed 10 km/h.
- minimum platform size  1m x 0,5m.

## Functionalities
* Can determine how much it is required to turn when given an input in degrees.
* Each motor is controlled with an input of a percentage with a whole number.
* The platform can return at what percentage the motors are going.
* It uses 2 motor-controlled wheels and four Swivel wheels.

## Required hardware
* [Platform that can carry up to 500 kg](http://www.directindustry.com/prod/zallys-srl/product-39519-1814678.html)
* [Swivel wheel](https://www.zwenkwielen.net/Zwenkwiel-160-mm)
* [Arduino Uno](https://www.kiwi-electronics.nl/arduino-uno-rev3-atmega328)
* [2 x 12v dc motor heavy load 51mm](https://etonm.en.alibaba.com/product/60608462874-803642344/12v_dc_motor_heavy_load_51mm.html#)
* [Motor driver/encoder](http://www.robotshop.com/en/10a-5-30v-dual-channel-dc-motor-driver.html)
* [2 hallsensors](https://github.com/R2D2-2017/R2D2-2017/wiki/Keyes-KY-024-Hall-Sensor)
* [Magnets](https://www.amazon.co.uk/d/6en/Adhesive-Magnetic-Magnets-12-5mm-Sticky-FRIDGE-MAGNET/B00Q54JJNY/ref=sr_1_1/259-1037664-5141433?s=kitchen&ie=UTF8&qid=1494242174&sr=1-1)

## Current state
### Video

[![Error 404](https://img.youtube.com/vi/kP4N2xEJbsw/0.jpg)](https://www.youtube.com/watch?v=kP4N2xEJbsw)

### The platform
This is a Rosbee platform controlled with a Raspberry Pi 3B. We have made it possible to communicate to the Rosbee's motor controller via a raspberry pi. Now we can have a multitasking processor that controles the platform, can revise and process sensor data. Later in this project we can power the Raspberry Pi with the battery from the Rosbee. So it can drive without any cables attached to it. This is a proof of concept hopefully we can use bigger, stronger and preciser motors in the future.  

### Available hardware
The platform, current motors and sonar sensor can be found in the epsilon cabiten in the TI-lab.
 
![platform](http://i.imgur.com/nu8wSjK.jpg)

![controller](http://i.imgur.com/8FOqEwJ.jpg)

### Code
This is Python code that is used to control the motors.
 
Where (( serial = serial.Serial("/dev/ttyAMA0", 38400, timeout=0.5) ))
    
    import serial
    import time

    class MotorControl:

        def __init__(self, serial):
            self.serialport = serial

        def forward(self, speed):
            self.serialport.write(bytes([0xAA, 0x0A, 0x08, speed]))
            self.serialport.write(bytes([0xAA, 0x0A, 0x0C, speed]))
            time.sleep(2)

        def reverse(self, speed):
            self.serialport.write(bytes([0xAA, 0x0A, 0x0A, speed]))
            self.serialport.write(bytes([0xAA, 0x0A, 0x0E, speed]))
            time.sleep(2)

        def left(self, speed):
            self.serialport.write(bytes([0xAA, 0x0A, 0x08, speed]))
            self.serialport.write(bytes([0xAA, 0x0A, 0x0E, speed]))
            time.sleep(2)
        
        def right(self, speed):
            self.serialport.write(bytes([0xAA, 0x0A, 0x0A, speed]))
            self.serialport.write(bytes([0xAA, 0x0A, 0x0C, speed]))
            time.sleep(2)

        def stop(self):
            self.serialport.write(bytes([0xAA, 0x0A, 0x08, 0]))
            self.serialport.write(bytes([0xAA, 0x0A, 0x0D, 0]))

### Classes
(TODO: Write the classes and what they do/why they are there (doxygen))

### Usage guide
(TODO: Write how to call and use the code)

### Software Decisions
(TODO: Write the choices we made in the code and why)

## Wikis
- [12v DC Motor](https://github.com/R2D2-2017/R2D2-2017/wiki/ET-SGM51-B-Gear--Motor)
- [Motor Driver/Encoder](https://github.com/R2D2-2017/R2D2-2017/wiki/%5Bmdd10a%5D-10A-5-25V-Dual-Channel-DC-Motor-Driver)
- [Hall Sensors](https://github.com/R2D2-2017/R2D2-2017/wiki/Keyes-KY-024-Hall-Sensor)
- [Swivel Wheel](https://github.com/R2D2-2017/R2D2-2017/wiki/Swivel-wheel)


## Future Possibilities/Aspirations
If the current hardware proves to be resilient enough, the platform might also be used outdoors.
Hardware upgrades could improve the speed and carrying capacity of the platform.
Suspension could add to the robot's ability to overcome small obstacles like dorpels.