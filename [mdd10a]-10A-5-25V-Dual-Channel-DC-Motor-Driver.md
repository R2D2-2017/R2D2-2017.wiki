# 10A 5-25V Dual Channel DC Motor Driver
Board for controlling power and rotation direction for a maximum of 2 channel DC motors. Each channel can be controlled by buttons or external input pins.

##  Specifications
* Maximum continuous motor current: 10A
* Peak motor current: 30A
* Logic input (high level): 3 - 5.5V
* Logic input (low level): 0 - 0.5V
* Maximum PWM frequency: 20khz

## Hardware overview
![](http://robotshop.com/letsmakerobots/files/field_primary_image/image021.png)

## Code example
**This code is written by author of this page and is not tested..**

    void setup() {
      // Power motor A
      pinMode(18, OUTPUT);
      // Direction motor A
      pinMode(23, OUTPUT);
   
      // Power motor B
      pinMode(17, OUTPUT);
      // Direction motor B
      pinMode(22, OUTPUT);

      // Turn motor A on
      digitalWrite(18, HIGH);
      // Turn motor B on
      digitalWrite(17, HIGH);
    }

    void loop() {
      delay(3000);
      // Change direction of each motor after 3 seconds
      digitalWrite(22, HIGH);
      digitalWrite(23, HIGH);
    } 

## Sources
- [Youtube](https://www.youtube.com/watch?v=IjEfjlvMEic)
- [User manual](http://www.robotshop.com/media/files/pdf/user-manual-mdd10a.pdf)
- [RobotShop](http://www.robotshop.com/en/10a-5-30v-dual-channel-dc-motor-driver.html)

## Part of: Indoor driving platform
- [Trello](https://trello.com/c/LgQmqt7q/203-indrpltf-indoor-driving-platform)
- [GitHub](https://github.com/R2D2-2017/R2D2-2017/wiki/Indoor-driving-platform)