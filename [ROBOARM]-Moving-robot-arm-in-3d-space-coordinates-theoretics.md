## Introduction
The movement of the robot’s arm is accomplished by using actuators. The current robot arm the “_uStepper Robot Arm Rev. 3_” uses 3 servo motors to rotate on the x,y and z axis. The goal of this research report is to find a method to be able to determine the robots arm grippers position from joint parameters. And to determine the joint’s parameters to get the desired position of the robot’s gripper. The aforementioned goals are related to a subject in mechanics titled kinematics. Kinematics is an in-depth mathematically complex subject. In this module only relevant micro parts of Kinematics will be treated to be able to reach the goals of this module.

## Concepts  
This chapter will treat some concept to get upcoming report content conceivable. abstract terminology will be used to as substantiation for this module goals and results. 

The introduction mentioned the robot gripper several times. The robot gripper will be mentioned in upcoming report content as end effector. In robotics, the end effector is a device connected to the end of a robotic arm, designed to interact with the world.
Degrees of freedom is in mechanics the number of parameters that determine the physical state of a system. Each degree of freedom is a joint on the robot arm. to determine the degrees of freedom in the robot’s arm we have to determine the joints being bended rotated, or translated by servo’s.

## The Robot  
A free body diagram was used with Denavit-Hartenberg convention. The diagram visually represents different types of degrees of freedom, end effector and branches connected between important robots parameters. The picture below is a result of a free body diagrams with determined params with different angles. 

<img src="http://i.imgur.com/NIbit05.png" width="250" height="250">
<img src="http://i.imgur.com/1cJ7yV8.png" width="300" height="300">
<img src="http://i.imgur.com/WxABIpn.png" width="250" height="250">
<img src="http://i.imgur.com/nTgy5ce.png" width="300" height="300">

## Forward Kinematics 

to determine the robots end effectors position from joint parameters, forward Kinematics method is used. This method adopts a set of robot parameters to determine the end effectors orientation and position. The required parameters are degrees of freedom angles. And its connected branches lengths.

The required parameters have been determined. The robot’s parameters were measured using measuring rod thus the measurements are within cm accuracy. With the measured parameters, the forward Kinematics method can be simplified excluding the rotation degree of freedom. The image below explains this method using a body diagram and simple 2D trigonometry equations. ![free body diagram with added parms + forward kinematics method](http://i.imgur.com/bM2tNY8.png)

## Inverse Kinematics 
To determine the joint’s parameters to get the desired position of the robot’s gripper, the inverse kinematics is used. Same parameters from the picture [free body diagram with added parms + forward kinematics method](free body diagram/ forward kinematics) have been used to use inverse Kinematics. 
Inverse kinematics calculations: 

Ψ = arccos((x^2 + y^2 - L1^2 - L2^2) / (2 * L1 * L2)) 

Θ = arcsin((y * (L1 + L2 * c2) - x * L2 * s2) / (x^2 + y^2)) 

where j1 rotation = (x^2 + y^2 - L1^2 - L2^2) / (2 * L1 * L2); 

and j2 = sqrt(1 - c2^2);


See [this page](https://github.com/R2D2-2017/R2D2-2017/wiki/%5BROBOARM%5D-Forward-and--Inverse-kinematics) for the used formulas and code examples.
