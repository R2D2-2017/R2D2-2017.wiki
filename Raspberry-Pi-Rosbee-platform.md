# The platform
This is a Rosbee platform controlled with a Raspberry Pi 3B. We have made it possible to communicate to the Rosbee's motor controller via a raspberry pi. Now we can have a multitasking processor that controles the platform, can revise and process sensor data. Later in this project we can power the Raspberry Pi with the battery from the Rosbee. So it can drive without any cables attached to it. This is a proof of concept hopefully we can use bigger, stronger and preciser motors in the future.  
 
![platform](http://i.imgur.com/nu8wSjK.jpg)

![controller](http://i.imgur.com/8FOqEwJ.jpg)

## Code
This is Python code that is used to control the motors. It's easy ones it works.
 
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
## Part of
[Driving platform](https://github.com/R2D2-2017/R2D2-2017/wiki/%5BCARRIER%5DIndoor-driving-platform)