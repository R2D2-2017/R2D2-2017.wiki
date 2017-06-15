## Introduction
The movement of the robot’s arm is accomplished by using actuators. The current robot arm the “_uStepper Robot Arm Rev. 3_” uses 3 servo motors to rotate on the x,y and z axis. The goal of this research report is to find a method to be able to determine the robots arm grippers position from joint parameters. And to determine the joint’s parameters to get the desired position of the robot’s gripper. The aforementioned goals are related to a subject in mechanics titled kinematics. Kinematics is an in-depth mathematically complex subject. In this module only relevant micro parts of Kinematics will be treated to be able to reach the goals of this module.

## Concepts  
This chapter will treat some concept to get upcoming report content conceivable. abstract terminology will be used to as substantiation for this module goals and results. 

The introduction mentioned the robot gripper several times. The robot gripper will be mentioned in upcoming report content as end effector. In robotics, the end effector is a device connected to the end of a robotic arm, designed to interact with the world.
Degrees of freedom is in mechanics the number of parameters that determine the physical state of a system. Each degree of freedom is a joint on the robot arm. to determine the degrees of freedom in the robot’s arm we have to determine the joints being bended rotated, or translated by servo’s.

## The Robot  
A free body diagram was used with Denavit-Hartenberg convention. The diagram visually represents different types of degrees of freedom, end effector and branches connected between important robots parameters. The picture below is a result of a free body diagrams with determined params with different angles. 

![free body diagram view 1](http://i.imgur.com/NIbit05.png = 250x250)
![free body diagram view 2](http://i.imgur.com/1cJ7yV8.png = 250x250)
![free body diagram used terms](http://i.imgur.com/WxABIpn.png = 250x250)
![free body diagram with added parms + forward kinematics method](http://i.imgur.com/bM2tNY8.png)



-- begin block of translated chris part --

The robot has two branches. The branch near ground level and one on top of the robot 
is called `Length 1 : L1` (branch 1). The one on top of the robot is  `Lenght 2 : L2 (branch 2).

The arm has two degrees of freedoms (joints) that depend on the XY motors:
- degrees of freedom 1, On the basis,  determines the slope of Length : l1 

- degrees of freedom 2, between Length1 : l1 (branch 1)  and Length2 ( branch 2) : l2, determines the slope of branch 2

scheme:

```
               Lenght 2
                |
                v

 --DOF2 -->   O-------<   <-- end efector
             /
            /  <-- Length 1
           /
          O   <-- --DOF1--
        |00 | <-- Servo motors Length1/ Length2(for XY position)
        |<0>| <-- Servo motor Y-rotation
       ___^___
```



Rotation of joint1 servo motor  (ie the engine on the base which affects length 1)
Changes the slope of length 1 relative to the ground

Rotation of joint2 servo motor  (ie the engine on the base which affects length 1)
Changes the slope of length 1 relative to the ground

The slope of arm2 relative to the ground is completely independent of the rotation of the first motor + the slope of Lenght 1.


for clarification: The effect of motor 1 movement:

```
        O-------<             
       /                        
      /                         _-O-------<
     /              -->      _--       
    O                      O-           
  |00 |                  |00 |          
  |<0>|                  |<0>|          
 ___^___                ___^___
```

The effect of motor 2 movement:

```
        O-------<              O
       /                      / \       
      /                      /   \      
     /              -->     /     \     
    O                      O       <    
  |00 |                  |00 |          
  |<0>|                  |<0>|          
 ___^___                ___^___
```
-- end of chris translated block--

## Forward Kinematics 

to determine the robots end effectors position from joint parameters, forward Kinematics method is used. This method adopts a set of robot parameters to determine the end effectors orientation and position. The required parameters are degrees of freedom angles. And its connected branches lengths.

The required parameters have been determined. The robot’s parameters were measured using measuring rod thus the measurements are within cm accuracy. With the measured parameters, the forward Kinematics method can be simplified excluding the rotation degree of freedom. The image below explains this method using a body diagram and simple 2D trigonometry equations. [free body diagram with added parms + forward kinematics method](free body diagram/ forward kinematics)

## Inverse Kinematics 
To determine the joint’s parameters to get the desired position of the robot’s gripper, the inverse kinematics is used. Same parameters from the picture [free body diagram with added parms + forward kinematics method](free body diagram/ forward kinematics) have been used to use inverse Kinematics. 
Inverse kinematics calculations
Ψ = arccos((x^2 + y^2 - L1^2 - L2^2) / (2 * L1 * L2)) 
Θ = arcsin((y * (L1 + L2 * c2) - x * L2 * s2) / (x^2 + y^2)) 
where j1 rotation = (x^2 + y^2 - L1^2 - L2^2) / (2 * L1 * L2); 
and j2 = sqrt(1 - c2^2);


-- begin block of translated chris part--
De draaiingen van joint1 en joint2 (welke rechtstreeks naar rotaties van motor1
en motor2 kunnen worden vertaald) kunnen als volgt bepaald worden met een
gegeven positie op het XY-vlak:

The twistsing of length 1 and length 2 (which could be translated directly to rotations of servo motor1
And servo motor 2 ) can be determined by a
Given position on the XY level:

We maken een driehoek met arm1, arm2 en de rechtstreekse lijn van de basis naar
de bestemming als zijden. De 3 zijden zijn bekend, daarmee kunnen we de hoeken
van de driehoek berekenen. Uit de hoek in de basis haal je de rotatie van joint1, uit de hoek tussen arm1 en arm2 haal je de rotatie van joint2.

We visualise a triangle on length 1, length 2 and the straight line from the base to
The destination as sides. The 3 sides are known, so we can do the corners
Of the triangle calculation. getting From the corner in the base  the rotation of Lenght 1, from the angle between Length 1 and Length 2, you get the rotation of Length 2.


check perl script `coordinates-prototype.pl` on `feat-roboarm-coordinates`
branch as reference (subroutine `arm_move`).

Here is an elaborated example:

Lengtth length 1:
 `A1 = 18.5`  (aproximation)

Length of length2 :
 `A2 = 20`

preferred position end effector:
 `P = (10,20)`

distance prefered position end effector to base:
 `D = sqrt(Px^2 + Py^2) = 22.36`

prefered slope position Relative to ground: (NB: Note Radials / Degrees)


 `H = atan(Py / Px) = 1.11 (63°)`

rotation of length1:
 `R1 = acos((A1^2 + D^2 - A2^2) / (2 * A1 * D)) + H = 121.1°`

riotation of length2:
 `R2 = R1 - pi + acos((A1^2 + A2^2 - D^2 ) / (2 * A1 * A2)) = 15.8°`


Los daarvan: De positie van joint2 kan bepaald worden als volgt:

Apart from that: The position of joint2 can be determined as the following:

position Length 2:
 `J2 = (A1 * cos(R1), A1 * sin(R1)) = (-9.6, 15.8)`


Position of the end effector can be determined as the following: 

Position end effector:
 `P = (J2x + A2 * cos(R2), J2y + A2 * sin(R2)) = (10.0, 20.0)`


example session in python3:

```python
# Inverse kinematics.

from math import *
A1 = 18.5
A2 = 20
P = (10,20)
D = sqrt(P[0]**2 + P[1]**2)
H = atan(P[1] / P[0])
R1 = acos((A1**2 + D**2 - A2**2) / (2 * A1 * D)) + H
R2 = R1 - pi + acos((A1**2 + A2**2 - D**2) / ( 2 * A1 * A2 ))

# Forward kinematics.

J2 = (A1 * cos(R1), A1 * sin(R1))
P = (J2[0] + A2 * cos(R2), J2[1] + A2 * sin(R2))
```

-> P is now equals to  P Which was initially set.
-- end of chris translated block --
