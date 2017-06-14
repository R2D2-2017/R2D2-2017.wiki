# *Robot arm*


## Table of contents
1. [Description](#description)
2. [Current State List](#current-state-list)
3. [Setup](#setup)
4. [Functionalities](#functionalities)
5. [Usage example](#current-usage-example)
6. [E2E tests](#e2e-tests)
7. [Module and Backlog-items](#module-and-backlog-Items)
8. [Current State](#current-state)

## Description
A robotic arm that consists of 3d printed materials.
The design is based on the [ustepper](https://www.thingiverse.com/thing:1774473).
The robot arm uses 3 servo motors to rotate on the x,y,z axis.
It will be controlled via commands send to a parser via wireless communication.
The robot will have a modulair I/O extender with pwm pins for different servo's at the end of it's arm, this can be used for multiple purposes such as different grippers.

## Current State List
For a more detailed explanation look further on the page for the [Current State](#current-state).
- IO Extender functionality with I2C-bus
- Wifi module sets up access point and detects connections

**TODO:**
- Get an extender with pwm like [this one](https://www.adafruit.com/product/815) and add servo movement.
- Proper TCP connection handling to receive commands

## Required hardware
- [3 Stepper motors](https://www.hobbyelectronica.nl/product/nema-17-stappen-motor-wt42byghw811/?gclid=CjwKEAjw3pTJBRChgZ3e7s_YhAkSJAASG9VrX_Rxfr1OJ5I6H160vzOV55bamqj2N2P8ucvUACA-thoCdRDw_wcB)
- [MicroSD card](https://tweakers.net/pricewatch/450789/samsung-evo-plus-32gb-microsdhc-card-+-sd-adapter.html)
- 3D printed parts based on the [ustepper](https://www.thingiverse.com/thing:1774473)
- [Arduino Due] **ADDLINK**
- [Microswitches] **ADDLINK**
- [KY-010 Optical broken module **templink**](https://tkkrlab.nl/wiki/Arduino_KY-010_Optical_broken_module)
- [RAMPS shield 1.4](http://reprap.org/wiki/RAMPS_1.4#Where_to_buy_RAMPS_1.4.2) (optional)
- 3 [A4983 motor drivers](http://reprap.org/wiki/Stepstick#Where_to_buy.3F)
- [Power Supply] **ADD LINK/ADD SPECS**
- [ESP8266](https://www.tinytronics.nl/shop/nl/communicatie/rf(id)-wifi-bt/esp8266-wifi-module-esp-12f-4mb)
- [MCP23017](http://www.microchip.com/wwwproducts/en/mcp23017) **this is a temporary solution, will be replaced with an [adafruit with pwn](https://www.adafruit.com/product/815)

## Setup
##### With RAMPS shield
Connect the RAMPS shield to the arduino due.
Connect the 3 A4983 motor drivers to the bottom 3 slots
Connect the motor labeled "motor-X" to the pins labeled "X" in the orientation with the openings in the header towards the A4983 motor driver. Do the same with Y and Z.

#### MCP23017 ( MOVING TO NEW PAGE LATER)
The MCP23017 can be powered with +5V. Therefore, we can connect VDD to the 5V terminal of the arduino. We connect VSS to ground. This completes the powering that's necessary for the MCP23017.
The GPB0-GPB7 and the GPA0-GPA7 are the 16 I/O ports.
NC is Not Connected so we leave that unconnected (or floating).
SCL is the serial clock line. It connects to analog pin 5 on the arduino, which is the analog clock pin.
SDA is the serial data line. It connects to analog pin 4 on the arduino, which is the analog data line.
INTA and INTB are interrupt pins for the outputs. Being that we are not going to use them here, we just leave them unconnected.
The RESET pin is if you want the outputs all reset to 0. Being that we aren't going to use this pin, we connect it permanently to +5V.
A0, A1, and A2 are the address pins. You only need be concerned about these pins if you are using multiple MCP23017 chips. These pins are externally biased, meaning you provide voltages to them to create different addresses. Since there are 3 pins, you can create a total of 8 different addresses (23=8). This is only necessary if you are connecting multiple ICs, so that we can distinguish between them. For example, if I grounded A2 and A1 and held A0 HIGH, this would create the address 001. Being that we are grounding all 3 pins, the address will for the address pins will be 000. But if you are connecting up to 8 MCP23017s, you will need to configure these pins so that each has a unique address: 000, 001, 010, 011, 100, 101, 110, 111. This way, you will be able to uniquely address each of them. 
#### Connecting MCP23017
In this circuit, the hardware connections are very simple.
To the I/O pins, attach a 220Ω resistor and an LED.
To power the pin, attach +5V to VDD and connect VSS to GND. This establishes power to the MCP23017 chip.
Leave the 2 NC (Not Connect) pins unconnected (or floating).
Connect pin 12 of the MCP23017, which is SCL (serial clock line) to analog pin 5 of the arduino. This allows the clock synchrony from the arduino to the I/O port expander chip.
Connect pin 13 of the MCP23017, which is the SDA (serial data line) to analog pin 4 of the arduino. This allows data transfer between the arduino and the I/O port expander chip.
Being that we are not working with interrupts, we leave INTA and INTB unconnected.
Being that we don't want to use the RESET pin, connect it to +5V, since it's active LOW. However, if you want to use this pin, you simply connect it to a digital pin on the arduino. If you want to reset all the outputs, then you draw this pin LOW in code.
Connect the address pins, pins A0, A1, and A2, to ground. This makes the address of these 3 pins 000. Later on in our code, this will be important for addressing this MCP23017 chip. 

### Writing  to MCP23017 with I2C ###
The [data of the MCP23017](ww1.microchip.com/downloads/en/DeviceDoc/21952b.pdf) shows the register and the bytes you have to send to configure or set certain pins on your MCP, the runDemo function in the I2C class sets a simple led on and off. Any explanation on sending on with the i2c will be found in the hwlib files. For the MCP you will have to put the pins as an output followed by a message setting the pins high or low.
***CODE in blok erbij zetten***




## Current Usage example
**TODO NEW TEST EXAMPLE**

**OUTDATED AS OF 08/06/2017**
```c++
    #include "ky101.hh"
    #include "parser.hh"
    #include "robot-arm.hh"
    #include "stepper.hh"
    #include "wrap-hwlib.hh"
    #include <sam3x8e.h>

    int main() {
      WDT->WDT_MR = WDT_MR_WDDIS;

      auto ky101Pin = hwlib::target::pin_in(hwlib::target::pins::d7);

      auto stepX = hwlib::target::pin_out(hwlib::target::pins::d20);
      auto dirX = hwlib::target::pin_out(hwlib::target::pins::d21);

      auto stepY = hwlib::target::pin_out(hwlib::target::pins::d5);
      auto dirY = hwlib::target::pin_out(hwlib::target::pins::d4);

      auto stepZ = hwlib::target::pin_out(hwlib::target::pins::d3);
      auto dirZ = hwlib::target::pin_out(hwlib::target::pins::d2);

      auto xLimitSwitch = hwlib::target::pin_in(hwlib::target::pins::d31);
      auto yLimitSwitch = hwlib::target::pin_in(hwlib::target::pins::d33);

      Ky101 ky101(ky101Pin);

      // TODO parser requires this hwlib fix - https://github.com/wovo/hwlib/pull/6
      hwlib::string<12> commandList[24] = {
          // Z axis test
          "WAIT_S 2",
          "Z 90",
          "WAIT_S 2",
          "Z -90",
          "WAIT_S 2",
          "Z 180",
          "WAIT_S 2",
          "Z -180",
          "WAIT_S 2",
          // Y axis test
          "Y 90",
          "WAIT_S 2",
          "Y -90",
          "WAIT_S 2",
          "Y 180",
          "WAIT_S 2",
          "Y -180",
          "WAIT_S 2",
          // X axis test
          "X 90",
          "WAIT_S 2",
          "X -90",
          "WAIT_S 2",
          "X 180",
          "WAIT_S 2",
          "X -240"
      };

      Stepper x(dirX, stepX);
      Stepper y(dirY, stepY);
      Stepper z(dirZ, stepZ);
      RobotArmController r(x, y, z, xLimitSwitch, yLimitSwitch, ky101);

      hwlib::cout << "START SEQUENCE"
                  << "\n";
      r.startup();
      hwlib::cout << "Position has been reset"
                  << "\n";
      for (auto command : commandList) {
        Status result = parseCommand(command, r);
        switch (result) {
        case Status::SyntaxError:
          hwlib::cout << "Syntax error"
                      << "\n";
          break;
        case Status::Succesful:
          break;
        case Status::Limit:
          break;
        }
      }
      hwlib::cout << "END SEQUENCE"
                  << "\n";
      r.startup();
      return 0;
    }
```

## E2E tests 
TODO ADD NEW E2E TEST**

### AXIS-test
```c++
//TODO parser requires this hwlib fix - https://github.com/wovo/hwlib/pull/6
    hwlib::string<12> commandList[23] = {
            // Z axis test
            "Z 90",
            "WAIT_S 2",
            "Z -90",
            "WAIT_S 2",
            "Z 180",
            "WAIT_S 2",
            "Z -180",
            "WAIT_S 2",
            
            //Y axis test
            "Y 90",
            "WAIT_S 2",
            "Y -90",
            "WAIT_S 2",
            "Y 180",
            "WAIT_S 2",
            "Y -180",
            "WAIT_S 2",

            //X axis test
            "X 90",
            "WAIT_S 2",
            "X -90",
            "WAIT_S 2",
            "X 180",
            "WAIT_S 2",
            "X -240"
    };
```
1. On boot of the machine we expect the robotic arm to reset it's start y position based on the micro switch.

2. After 2 seconds the sequence will start and Z axis will turn 90 degrees and back with 2 seconds of wait time in between
3. after 2 seconds the Z Axis will turn 180 degrees and back with 2 seconds wait time in between
4. after 2 seconds the Y axis will turn 90 degrees and back with 2 seconds wait time in between
5. after 2 seconds the Y axis will turn 180 degrees and back with 2 seconds wait time in between
6. after 2 seconds the X axis will turn 90 degrees and back with 2 seconds wait time in between
7. after 2 seconds the X axis will turn 180 degrees and back with 2 seconds wait time in between
8. after the sequence has been completed it will return it's Y position back to where it started 

*[Test sequence result](https://www.youtube.com/watch?v=pghwUvsY8FM&feature=youtu.be)*

## Module and Backlog-items
- [MODULE](https://trello.com/c/IqMnRQfb/11-roboarm-robot-arm)
- [ROBOARM-01&2](https://trello.com/c/xN5thA7W)
- [ROBOARM-03](https://trello.com/b/pnpv0yJl) 


## Current State

**14-06-2017**
TODO, Paul -> wifi, David arm, Matthijs i2c ,Chris/Annes 3dmap,jeroen switches(?)

The wifi module can setup an access point that can be connected to. Opening a TCP socket to the arduino on port 333 works and is detected by the arduino. Receiving data currently returns an error from the ESP8266 however. This problem still needs to be researched to get fixed. To get the output of `hwlib::cout` on the wifi branch the baudrate is changed to 9600 to be able to work with the baudrate of the ESP8266.

**08-06-2017**

The project has been passed on to the next group. The first task will be the cleaning and ordering of the available hardware, this list wasn't complete. During this sprint the group will focus on optimisation and functionality. Adding wireless communication to control the robot, fixing the microswitches to optimize positioning and adding a modulair socket. 

The movement will be updated to move in a 3D space with servo's working together instead of seperate commands to each servo. 
The whole circuit will be rewired to avoid further disconnection problems.
(Any further information will be available on the Trello board : (link) )



**06-06-2017**

The motor controller interface has been made and can be used to control 3 different stepper motors.
The robot is almost ready to be assembled we're waiting on some ball bearings to make the design complete.
Command parser for the robot arm is still under construction but almost ready to be implemented with the arm controller


The end of the sprint marks the end of an era. An era of frustration 



**03-06-2017**

Below one may a slightly smaller list with things that are still being worked on:  
- Intergration of the parser in the roboarm-controller branch. 
- Intergration of microswitch code in the roboarm-controller branch.
- Code writing for smoothing of the steps taken buy the stepper motor.


**02-06-2017**

The robot is now fully assembled with the actual bearings in place. In the meantime, the 3d-printer was just standing there , missing our gentle touch, so we've printed and assembled the gripper. The microswitches have been added at the back of the gears. Some code has been written for the little buggers. All of the h-bridges are added and connected to the stepper motors. Below is a list of things still in progress:

- Intergration of the parser in the roboarm-controller branch. 
- Implementation of KY-010 + funtion to find start-position using the KY-010 and microswitches. 
- Intergration of microswitch code in the roboarm-controller branch.
- Code writing for smoothing of the steps taken buy the stepper motor.


**29-5-2017**

The robot is now fully assembled and ready to go. And with that we mean that it is temporarily fixed. During the construction of the robot we encountered several issues. Some of which we solved. Most of the issues stem from a simple - though fairly painful - lack of quality raw materials. The following is list of the things that went wrong and the fixes that we made to the design to make it just that much better:

 - The wrong size of aluminum tubing is used. This does not affect structure integrity. Probably. This was caused by the fact that local hardware stores only stock three sizes of tubing. Time did not allow for the internet to make sure we had the right size. The rod size used right now is 14x1 which leads to a 13 mm radius hole. We need a bigger hole. Ideally, 2 mm wider. We needed a 16x1. 

- This inherently leads to the next problem. This problem is a direct result of the tube size problem. There are some specific and quite vital parts that need to fit said tube. This part is called the rod_end_15mm, some of you might already have spotted the problem here. The hole in the tube was simply to tight to fit the part. This meant we had to edit some of the 3d models (.stl files ) that are used to print this specific part of the robot to both fit the ball bearing and fit into the hole of the smaller rod. The specific files changed are: [ rod_end_15mm.stl ]	[ rod_end_15mm_mirror.stl ].
The files that replaced them are: [ rod_end_11x11mm_new ] [ rod_end_11x11mm_mirror_new ]. These can be found on Trello.

- Ball bearings make things run smooth. This effect does not extend itself to delivery logistics. A certain country to the far east of us failed to deliver us the ball bearings we need. The 12 624z ball bearings that we ordered did not arrive in time. But where Chinese border security fails, computer engineer students rise. To the surprise of many, you can 3d print ball bearings. Which sounds like a great idea! They have many pro's! There is this one website that says using them in high load applications, like cranes, is unwise to use them due to failure under high stress. (http://www.designworldonline.com/a-guide-to-ball-bearing-materials/) Which should probably make this a temporary fix. 

So, that's the construction part.
For the software part the interface has been written and calibrated to the motor.
We decided to use the microstep option in the stepper motor for more precision. The axes of the robot can now turn based on a given degrees. Checkout the usage example to see how you can use the interface.
We are still working on limiting the motors so they don't spin into the arm it's self. We are tackling this problem by using microswitches on specific positions of the robotic arm.

![Wiring](http://i.imgur.com/x0CKy42.png)
![MicroSwitches](http://i.imgur.com/aDbvs34.png)
![Current robotic arm](http://i.imgur.com/b5iVYaZ.png)