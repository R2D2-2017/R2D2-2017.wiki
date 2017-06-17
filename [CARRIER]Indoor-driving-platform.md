# IDP (Indoor Driving Platform)
_codename: INDRPLTF_
[Trello Link](https://trello.com/c/LgQmqt7q/203-indrpltf-indoor-driving-platform)
## Table of contents
* [Description](#description)
* [Functionalities](#functionalities)
* [Required Hardware](#required-hardware)
* [Current state](#current-state)
* [Videos](#video)
* [Available hardware](#available-hardware)
* [Code](#code)
* [Classes](#classes)
* [Usage Guide](#usage-guide)
* [Software decisions](#software-decisions)
* [E2E tests](#e2e-tests)
* [Handy Wikis](#wikis)
* [Future tasks](#future-possibilities/aspirations)
---
## Description
A platform that can drive forward, backward and rotate.
By using bluetooth serial as a communication
## Requirements

- max load 500kg.
- max speed 10 km/h.
- minimum platform size  1m x 0,5m.

## Functionalities
* The platform can return at what percentage the motors are going.
* It uses 2 motor-controlled wheels and four Swivel wheels.
* Can be controlled using bluetooth
* Can avoid obstacles in multiple situations

## Required hardware
* [Platform that can carry up to 500 kg](http://www.directindustry.com/prod/zallys-srl/product-39519-1814678.html)
* [Swivel wheel](https://www.zwenkwielen.net/Zwenkwiel-160-mm)
* [Raspberry pi zero w](https://www.kiwi-electronics.nl/raspberry-pi/raspberry-pi-zero/raspberry-pi-zero-w) Currently using @bob-thomas his rpi zero w.
* [8 gig micro sd](https://www.kiwi-electronics.nl/Transcend-8GB-Class-10-MicroSDHC-UHS-1?search=microsd) Currently using @bob-thomas his micro sd
* [powerbank](https://www.bol.com/nl/p/powerbank-5600-mah-perfect-voor-pokemon-go-wit/9200000074368926/?suggestionType=browse) currently using @bob-thomas powerbank
* [2 x 12v dc motor heavy load 51mm](https://etonm.en.alibaba.com/product/60608462874-803642344/12v_dc_motor_heavy_load_51mm.html#)
* [Motor driver/encoder](http://www.robotshop.com/en/10a-5-30v-dual-channel-dc-motor-driver.html)
* [2 hallsensors](https://github.com/R2D2-2017/R2D2-2017/wiki/Keyes-KY-024-Hall-Sensor)
* [Magnets](https://www.amazon.co.uk/d/6en/Adhesive-Magnetic-Magnets-12-5mm-Sticky-FRIDGE-MAGNET/B00Q54JJNY/ref=sr_1_1/259-1037664-5141433?s=kitchen&ie=UTF8&qid=1494242174&sr=1-1)

## Current state

## The platform
This is a Rosbee platform controlled with a Raspberry Pi zero w. We have made it possible to communicate to the Rosbee's motor controller via a raspberry pi. Now we can have a multitasking processor that controles the platform, can revise and process sensor data. Later in this project we can power the Raspberry Pi with the battery from the Rosbee. So it can drive without any cables attached to it. This is a proof of concept hopefully we can use bigger, stronger and preciser motors in the future. 

The platform can be controlled by pairing your phone or any other bluetooth serial capable device. And using a bluetooth serial app to send commands like `FORWARD`, `BACKWARDS`, `LEFT`, `RIGHT`

## Video
[Link](https://www.youtube.com/watch?v=0I-G7ZGYIOo&feature=youtu.be), [second test](https://www.youtube.com/watch?v=Pdj00al9pRo&feature=youtu.be)

## Available hardware
The platform, current motors and sonar sensor can be found in the epsilon cabiten in the TI-lab.
 
![platform](http://i.imgur.com/nu8wSjK.jpg)

![controller](http://i.imgur.com/8FOqEwJ.jpg)

![sonarsensor](http://i.imgur.com/KFzSX7z.jpg)

## Code
### Old python implementation
This is Python code that is used to control the motors.
 
Where (( serial = serial.Serial("/dev/ttyAMA0", 38400, timeout=0.5) ))
```python=3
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
```
### Current c++ implementation
The raspberry pi zero is being used in the implementation.
The serial port for the raspberry pi zero w is `/dev/ttyS0`
The motor runs on a baudrate of 38400 and the bluetooth serial runs on a baudrate of 9600

To control the motors the motorController class can be used. An example of how to use this class can be found below. The last send command will be repeated until another command is added.
``` c++=1
int main(void) {
    // Wiringpi pin setup
    wiringPiSetup();

    // Pin configuration - https://pinout.xyz/pinout/wiringpi
    int statusLed = 29;
    int trigger   =  4;
    int echo      =  5;

    //Declaration of the system classes
    MotorController controller("/dev/ttyS0", 38400);
    SerialCom       serialCom("/dev/rfcomm0", 9600);
    HcSr04          sonarSensor(trigger,echo);
    Carrier::CarrierController stateMachine(controller, sonarSensor, 50, 50);

    // Quick bluetooth status led
    pinMode(statusLed, OUTPUT);

    //If not connected to bluetooth serial blink and poll to connect
    while (serialCom.init() == 0) {
        digitalWrite(statusLed, 1); // On
        delay(1000);
        digitalWrite(statusLed, 0); // off
    }
    digitalWrite(statusLed, 1); // On

    //When connected go into the carrier state loop
    while (true) {
        //Read command from the bluetooth serial com
        std::string command = serialCom.readCommand();
        if (command != "-1") {
            if (command.find("FORWARD") != std::string::npos) {
                serialCom.write("GOING FORWARD");
                stateMachine.setState(Carrier::CarrierState::Forward);
            } else if (command.find("BACKWARD") != std::string::npos) {
                serialCom.write("GOING BACKWARD");
                stateMachine.setState(Carrier::CarrierState::Backward);
            } else if (command.find("STOP") != std::string::npos) {
                serialCom.write("STOPPING");
                stateMachine.setState(Carrier::CarrierState::Idle);
            }
            printf("%s", command.c_str());
        }
        stateMachine.update();
        delay(100);
    }
}

```

## Classes
### SerialCom
Serial com is a simple generic class that uses wiringSerial.h
it has 3 public functions excluding the constructor.

#### init()
This function tries to connect to the given serial port.
When connected it will return 1 if it fails to connect it returns a 0.

#### readCommand()
This function reads from the serialport until it finds a command.
If a command is found it will return a string with the command if a command isn't found it will return a "-1"

#### write(std::string data)
This function writes a std::string to the connected serial port

### MotorController
Motor controller is a simple class that can be used to send commands to the Qik2s12v10. This controller class has prefixed function to move forwards,backwards, left and right to send specific commands the Qik the motor class can be used. 

#### forward(int speed)
Moves rosbee forwards at given speed. Speed needs to be between 0 and 127.

#### backward(int speed)
Moves rosbee backwards at given speed. Speed needs to be between 0 and 127.

#### right(int speed)
Stops right motor and moves left motor at given speed, this results in a right turn. 
Speed needs to be between 0 and 127.

#### left(int speed)
Stops left motor and moves right motor at given speed, this results in a left turn.
Speed needs to be between 0 and 127.

#### stop()
Stop both motors.  

#### Motor 
This class is used to send commands and opens a serial port at given portname and baudrate. 

#### sendCommand(char hexCommand, int speed)
Sends command to Qik in startbit-deviceId-hexCommand-speed order.  

### CarrierController
This class is used to control autonomous and non-autonomous motion.

#### forward(float distance)
Starts moving the robot forwards.

#### backward(float distance)
Starts moving the robot backwards.

#### left(float degrees)
Starts rotating around its axis counter-clockwise.

#### right(float degrees)
Starts rotating around its axis clockwise.

#### stop()
Stops the motors.

#### setSpeed(float speed)
Sets the speed.

#### update()
Update tick for the controller. Allows the controller to perform the actions for the current state, during which the controller may change state.

#### currentState()
Returns the current state

#### timeUntilDestination(float dist)
Calculates the time needed to travel the given distance (meters) in nanoseconds

#### distanceTraveled(time_point elapsedTime)
Calculates the traveled distance based on the elapsed time

(TODO: Write the classes and what they do/why they are there (doxygen))

### Hc-sr04
This class is used to measure distance in CM using the Hc-sr04 sonar sensor.

#### getDistance()
Returns distance in centimeter. 
### HallSensor
This class is used to implement a hall sensor. It's not very exciting

####get()
This returns the state of the hallsensor. 1 means magnetic field is detected and 0 means nothing is happening. 


### Usage guide
#### SerialCom
``` c++=1
#include <iostream>
#include <string>
#include <stdio.h>
#include <wiringPi.h>
#include <wiringSerial.h>
#include "serial-com.hh"
using namespace std;
int main() {
    SerialCom serialCom("/dev/rfcomm0", 9600); //setup serial connection
    // poll until successful connection 
    while(serialCom.init() == 0) { 
        delay(1000);
    }
    while(true){
        string command = serialCom.readCommand();
        if(command != "-1") {
            if(command.find("FORWARD") != string::npos) {
                serialCom.write("GOING FORWARD");
            } else if(command.find("BACKWARD") != string::npos) {
                serialCom.write("GOING BACKWARD");
            } else if(command.find("LEFT") != string::npos) {
                serialCom.write("GOING LEFT");
            } else if(command.find("RIGHT") != string::npos) {
                serialCom.write("GOING RIGHT");
            }
            printf("%s", command.c_str());      
        }
    }
    return 0;
}
```

### Software Decisions


#### SerialCom
We chose to use a class for serial communication instead of only using the methods WiringSerial.h gives us. The reason why we made a class is to scope the wiringSerial methods to our needs like reading commands and writing strings.

#### MotorController and Motor 
For these classes is decided to use wiringSerial. After research this seemed to be the only way to open a serial port on the Raspberry Pi zero W with gpio support. 

#### CarrierController
CarrierController was created as a state machine given that it always will be in one state, and so that additional functionality could easily be added. It follows the state interface pattern by having a stateInterface on which the states inherit from as for now we have the states [Forward, Backward, Idle] these are seperate classes with their own update method and fully customizeable 

#### ICarrierState and the Forward, Backward, Idle States

![diagram](http://i.imgur.com/jZVLUCJ.png)
These states inherit from their interface ICarrierState which consists of 2 virtual methods `void update()` and `CarrierState getState()` I decided that every state that inhertis the interface should have a update and a getState method so the developer can easily figure out what state is active. Before we used a simple switch statement with different logic but it decided to get more complicated as the project grew we now have the ability to extract all state specific logic into their own classes and scope. Giving use a clear view of what each state does and how it should act

#### Hc-sr04 
For this class it was decided to return the distance in centimeters, after all it's probably going to be used in a collision detection kinda way, so centimeters makes more sense. 

### E2E tests
* [Bluetooth movement tests](https://docs.google.com/document/d/1mPvXSGTNVoaO7fpK_GR6OcejiMRP_B-D-TmpmeKg6lA/edit)
* [SonarSensor test](https://docs.google.com/document/d/1B9O1eGsQ8w7l2xth8HnM-MNH0SwHqzJ5q9ofwDg64b4/edit) ![Sonartest](http://i.imgur.com/KFzSX7z.jpg)

## Wikis
- [12v DC Motor](https://github.com/R2D2-2017/R2D2-2017/wiki/ET-SGM51-B-Gear--Motor)
- [Motor Driver/Encoder](https://github.com/R2D2-2017/R2D2-2017/wiki/%5Bmdd10a%5D-10A-5-25V-Dual-Channel-DC-Motor-Driver)
- [Hall Sensors](https://github.com/R2D2-2017/R2D2-2017/wiki/Keyes-KY-024-Hall-Sensor)
- [Swivel Wheel](https://github.com/R2D2-2017/R2D2-2017/wiki/Swivel-wheel)


## Future Possibilities/Aspirations
If the current hardware proves to be resilient enough, the platform might also be used outdoors.
Hardware upgrades could improve the speed and carrying capacity of the platform.
Suspension could add to the robot's ability to overcome small obstacles like dorpels.