Classes

MotorControl:

This class uses a serial port that is given to the constructor to communicate with an Qik 2s12v10 dual Dc motorcontroller.
The serial port is used to send commands that consist of a set of bytes.
Example:
```Python
self.serialport.write(bytes(["Startbyte", "Device ID", "Motor ID", "speed"]))
```
The start byte acts as a sort of header 

Sonar:
is the class that make it possible to detect an object and measure the distance to that object. 

HallSensor:



