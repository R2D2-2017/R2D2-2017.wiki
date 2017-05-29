# *Robot arm*
> https://trello.com/c/IqMnRQfb/11-roboarm-robot-arm
---

## Description
A robotic arm that consists of 3d printed materials.
The design is based on the [ustepper](https://www.thingiverse.com/thing:1774473).
The robot arm uses 3 servo motors to rotate on the x,y,z axis.
It will be controlled by reading in instructions from text/json file from an sd card.

## Current State
The motor controller interface has been made and can be used to control 3 different stepper motors.
The robot is almost ready to be assembled we're waiting on some ball bearings to make the design complete.
Command parser for the robot arm is still under construction but almost ready to be implemented with the arm controller

## Requirements
- Should be able to turn, go up and down on the first joint (see photo) and the same on the second joint
- The joins(y and x axis) should be able to turn 180 degrees
- The maximum rotation of the z-axis should be 360 degrees
- Size To be refined

## Functionalities
- Can grab things with a mechanism displayed in the image (see attachments)
- Can execute instructions from a text/json-file (this are just two possible file types, others can be used too)
- Can translate commands like (LEFT 45 UP 20) to servo-commands. 
- Can communicate by using <insert protocol here> (some more research has to be done for this to determined which protocol works best)

## Required hardware
- [3 Stepper motors](https://www.hobbyelectronica.nl/product/nema-17-stappen-motor-wt42byghw811/?gclid=CjwKEAjw3pTJBRChgZ3e7s_YhAkSJAASG9VrX_Rxfr1OJ5I6H160vzOV55bamqj2N2P8ucvUACA-thoCdRDw_wcB)
- [MicroSD card](https://tweakers.net/pricewatch/450789/samsung-evo-plus-32gb-microsdhc-card-+-sd-adapter.html)
- 3D printed parts based on the [ustepper](https://www.thingiverse.com/thing:1774473)
## Backlog-items
- [ROBOARM-01](https://trello.com/c/xN5thA7W)