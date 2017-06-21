> Reviewed by Phillipe Zwietering on 15-6-2017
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
This is wiki page for a Robot arm. This Arm will be constructed using instructions from an existing project 'UStepper'. The robot arm uses three stepper motors for the movement of the arm itself. This gripper uses a single servo controlled by a Servo driver through I2C with the possibility of adding more servo's. These motors are controlled by an Arduino Due. To be able to reach the required voltage for the stepper motors a shield[name and link] is used combined with a 12 volt source. An ESP is added for possible control through Wifi.


## Current State List
The current state describes the current functionalities in a TL:DR format ( For a more detailed explanation look further on the page for the [Current State](#current-state).), different groups have worked through several sprints, requirements and functionalities might have been changed or removed. Another list will describe possiblilities for further progressions, of course these aren't set, but might give future generations some insight. 

- IO Extender functionality with I2C-bus
- Commands can be sent through WIFI which the robot executes
- Robot can move to a set of coordinates
- M1 and M2 move untill they hit their start position buttons at startup
- Gripper can open and close with a pwm over i2c.

**TODO:**
- Purchase new materials ( pipes) for the arms.
- Fix the beep within the stepper motors

## Hardware
- [3 Stepper motors](https://www.hobbyelectronica.nl/product/nema-17-stappen-motor-wt42byghw811/?gclid=CjwKEAjw3pTJBRChgZ3e7s_YhAkSJAASG9VrX_Rxfr1OJ5I6H160vzOV55bamqj2N2P8ucvUACA-thoCdRDw_wcB)
- 3D printed parts based on the [ustepper](https://www.thingiverse.com/thing:1774473)
- [Arduino Due] (Currently using the arduino of David D, next group will have to provide itś own)
- [Microswitches]

- [RAMPS shield 1.4](http://reprap.org/wiki/RAMPS_1.4#Where_to_buy_RAMPS_1.4.2)
- 3 [A4983 motor drivers](http://reprap.org/wiki/Stepstick#Where_to_buy.3F)
- [Power Supply](https://www.tinytronics.nl/shop/nl/voedingen/12v/12v-2a-adapter-met-dc-jack)
- [ESP8266](https://www.tinytronics.nl/shop/nl/communicatie/rf(id)-wifi-bt/esp8266-wifi-module-esp-12f-4mb) (Currently property of David D, can be used but should be replaced with one for the project)
- [PCA9685](https://www.adafruit.com/product/815) (Provided by Matthijs)
- [Servo SG90 motor](https://www.tinytronics.nl/shop/nl/robotica/motoren/motor/sg90-mini-servo) (Currently property of David D, can be used but should be replaced with one for the project)

## Setup
If you have gathered the required hardware you can start with setting
up the project. The photo's below will provide insight on circuitry.

The stepper motors are tagged corresponding with the axis noted on the shield. These shouldn't be hard to connect
![](http://i.imgur.com/990UziP.jpg)
![](http://i.imgur.com/mJq7F4W.jpg)
connect these pins corresponding to the picture. [ Pin description to be added]
![](http://i.imgur.com/gGZk9AJ.jpg)
Below are the wires for the microswitches, Orange for X,Yellow for Y, Green for Z and White for ground.
![](http://i.imgur.com/Av74yrU.jpg)
The picture below shows the connection to the Servodriver.the Red Wire powers the microcontroller. Green powers the servo's ( might need to be upped when more are added) Yellow is the SLC pin and Blue is SLA
![](http://i.imgur.com/160Jgec.jpg)


### With RAMPS shield

Connect the RAMPS shield to the arduino due.
Connect the 3 A4983 motor drivers to the bottom 3 slots
Connect the motor labeled "motor-X" to the pins labeled "X" in the
orientation with the openings in the header towards the A4983 motor
driver. Do the same with Y and Z.

The motors, labeled X, Y and Z, will be referred to as M2, M1 and M3
(in that order) from here on and in the code.
In this configuration, M1 controls the slope of the first half of the
arm, M2 controls the slope of the second half leading to the hand, and
M3 controls the rotation of the base.

See [this page]([ROBOARM]-Forward-and--Inverse-kinematics) for a more
in-depth description of how the robot arm is mapped in code.

## Current Usage example
The current project contains a robot-arm-tester class, containing a usage example [link naar class of code]

## E2E tests 
Connect the roboarm like described in the [Setup](#setup).
Connect to the wifi network of the roboarm: `ROBOARM` with password `123454321`.
Connect to the roboarm server with a telnet like program to ip `192.168.4.1` with port `333`. For example on Linux with netcat run `nc 192.168.4.1 333`.

After a command is done executing the roboarm response with `done`.

### Test sequence:
Run the command `TEST 2` to run the second test. There are 2 tests and with 0 the roboarm runs the tests one after the other.

### Wi-Fi test:
Run the command `ping` and the roboarm will respond with `pong`.

### Individual motor test:
Run the command `M1 -50` and the roboarm will turn motor 1 50 degrees forward.
Run the command `M2 -20` and the roboarm will turn motor 2 30 degrees forward.
Run the command `M3 -90` and the roboarm will turn motor 3(the base) 90 degrees left.
Run the command `M3 90` and the roboarm will turn motor 3(the base) 90 degrees right.

### Gripper test:
Run the command `OPEN` and the roboarm will open the gripper.
Run the command `CLOSE` and the roboarm will close the gripper.

### Reset test:
Run the command `RESET` and the roboarm will 

### Arm test with coordinates:
Run command `MOVETO 20 0 0` and the roboarm will go to the specified (x,y,z) coordinates relative to the roboarm.

## Spacial positioning test
 
The coordinate conversion system can be tested as follows:

1. Flash the current robot arm code.
2. Connect the robot to the power supply.
3. Wait for the startup to complete (Arms will reset to initial position against their microswitches)
4. Connect to the robot's access point: ROBOARM
5. Connect to TCP address 192.168.4.1 port 333 with netcat or similar (`nc 192.168.4.1 333`)
6. Send `MOVETO `, followed by X, Y (in cm), and Yrot (in degrees)
   numbers, separated by spaces. (e.g. `MOVETO 20 20 0`)
7. Check that the robot moves to the given X,Y,Yrot coordinates, approximately.

You can repeat step 6 and 7 with any coordinate you like. If you give
out-of-range coordinates (e.g. `40 40 0`), the robot should refuse to
move.
The arm should move in range of all valid coordinates that are within
reach, taking the gear limits into consideration.

For a visualization, you can run the prototype script
`coordinates-prototype.pl` with the X and Y values as parameters.
You can compare the positioning of the virtual arm drawn by the script
with the real arm's position. Note that this prototype works in 2D
only, only motors M1 and M2 are taken into account.

## Monkeytest
- Connect the circout according to the setup pictures/inscructions
- Turn on the power supply
- The Robotarm will find his boundaries
- (Wifi magic on linux)
- Type this command [Coordinates to be defined]
- Type close and the the gripper will close
- Type open and the gripper will open
- press CTRL-C to leave netcat



## Module and Backlog-items
Trello was used to plan and track activities during the sprints, the module card is a description of the fist vision of the project. The first backlog is a vertical slice of this vision, the other backlogs build upon the first, enhancing functionalities.
- [MODULE](https://trello.com/c/IqMnRQfb/11-roboarm-robot-arm)
- [ROBOARM-01&2](https://trello.com/c/xN5thA7W)
- [ROBOARM-03](https://trello.com/b/pnpv0yJl) 


## Current State

These state descriptions are in chronological order.
See [sprint 3](#sprint-3) for the current state

### SPRINT 1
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
*[Test sequence result](https://www.youtube.com/watch?v=pghwUvsY8FM&feature=youtu.be)*

*[Test sequence result sprint 2](https://www.youtube.com/watch?v=UrEbW9myI1Y)*

### SPRINT 2
**14-06-2017**
TODO, Paul -> wifi, David arm, Matthijs i2c ,Chris/Anas 3dmap,jeroen switches(?)

--Wifi module--
The wifi module can setup an access point that can be connected to. Opening a TCP socket to the arduino on port 333 works and is detected by the arduino. Receiving data currently returns an error from the ESP8266 however. This problem still needs to be researched to get fixed. To get the output of `hwlib::cout` on the wifi branch the baudrate is changed to 9600 to be able to work with the baudrate of the ESP8266.

--Switches--
2 of the 3 stop-switches are bad. Of the 2 switches connected to the pink T-piece, the lower one works as for signalling, but the white button is misaligned by a few mm and should be moved more to the middle. The top switch simply doesn't work, probably because of bad soldering. The 3th switch which is supposedly to be used on the rotating platform is otherwise undocumented. Suspected to be a KY-010 broken[sic?] optical sensor. It doesn't seem to work however.

--Arm--
The arm runs it's tests, but is unstable and measures does not seam to be correct. 

--I/O Extender--
To acuire a modular arm socket we applied an i/o extender, research is available on this wiki page, It was quite a hassle getting it to work through the shield and finding out too late about the lack of a pwn pin on the extender, although the i2c class gives a small example on how the new extender would be applied on the next sprint

--Moving robot arm in 3d space coordinates--
A research report is available for Moving robot arm in 3d space coordinates. Inverse and forward kinematics methods used to determine to determene degrees of freedom parameters for desired end effectors coordinates and to determene end effectors coordinates from joint parameters with the help of inverse and forward kenimetics. We never got the oppurtunity to test it on the robot itself because robot was occupied and used in circuit clean up task. Also because of the large scope of this task. However intead there is a prototype written in perl that animates the movement in space in 2D.

Anas' research report can be found [here]([ROBOARM]-Moving-robot-arm-in-3d-space-coordinates).
Chris' algorithm description can be found [here]([ROBOARM]-Forward-and--Inverse-kinematics).

--WIRING OF CURRENT STATE--
![Ramps shield](http://i.imgur.com/tA40GPK.jpg)
![Arm](http://i.imgur.com/nrGOAAI.jpg)
**08-06-2017**

The project has been passed on to the next group. The first task will be the cleaning and ordering of the available hardware, this list wasn't complete. During this sprint the group will focus on optimisation and functionality. Adding wireless communication to control the robot, fixing the microswitches to optimize positioning and adding a modulair socket. 

The movement will be updated to move in a 3D space with servo's working together instead of seperate commands to each servo. 
The whole circuit will be rewired to avoid further disconnection problems.
(Any further information will be available on the Trello board : (link) )

### Sprint 3
**20-06-2017**
Functionality was the main subject of this sprint. Adding wifi, space projection and a socket for multiple servo's. There three things have been succesfull. Though the state of the project is debatable. The construction was sub-par. Measurements taken weren't precise, because of these deviations the performance of the arm is lacking. The current performance might be good enough to run a few set movements that wont show these malfunctions. Thus our recommendation is to thouroughly go through the materials and it's sizes and measurements. 

The robot arm responds to commands sent through wifi and can move to given coordinates which it translates to rotations for it's stepper motors. The gripper can open and close through the i2c pwm extender it still needs to be connected to the end of the robot arm however.

