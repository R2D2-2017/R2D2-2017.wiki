# KY 003 Hall sensor
A Hall Sensor is a sensor that measures magnetic fields. This can be very useful for various applications such as wheel speed measurement, but also the replacement of pot-meters. You can put a magnet on a wheel and than measure how many times it has passed you in a minute. With the data you get from that you can calculate the number of rotations the wheel made.

[[img/233434153.jpg]]

## What is the hall effect

When a electrical current goes through a semiconductor it moves electrons in a straight line (shown as blue dots).
When the semiconductor comes into contact with a magnetic field, the electrons move to either side of the semiconductor, causing a potential between the sides of the semiconductor. This potential is what's measured in the hall sensor.

Hall sensors come in digital and analog versions. Most digital Hall sensors -like the ky-003- are equiped with a so called Schmitt-trigger. This is a logical compoment that adds a double threshold to a digital sensor. This stabilizes the output signal by holding the output high or low until the corresponding threshold is passed.


[[img/hall-effect-animation.gif]]
## Example code
### Uses IC - 3144EUA-S 
    const int hallPin = 12;     // Hall sensor pin
    const int ledPin =  13;     // Led pin
    int hallState = 0;          // status pin
    
    void setup() {
      // set's pin as output:
       pinMode(ledPin, OUTPUT);     
      // set's hall effect sensor pin as input:
      pinMode(hallPin, INPUT);    
    }
    
    void loop(){
      // read hall effect sensor:
      hallState = digitalRead(hallPin);
      if (hallState == LOW) {      
        digitalWrite(ledPin, HIGH);  // LED on: 
      } 
      else {
        digitalWrite(ledPin, LOW);  // LED off: 
      }
    }

## Features and benefits
- Superior Temp. Stability for Automotive or Industrial Applications
- 4.5 V to 24 V Operation … Needs Only An Unregulated Supply
- Open-Collector 25 mA Output … Compatible with Digital Logic
- Reverse Battery Protection
- Activate with Small, Commercially Available Permanent Magnets
- Solid-State Reliability
- Small Size
- Resistant to Physical Stress

## Absolute maximum ratings at TA = +25°C
- Supply Voltage, VCC:              28 V
- Reverse Battery Voltage, VRCC:   -35 V
- Magnetic Flux Density, B:         Unlimited
- Output OFF Voltage, VOUT:         28 V
- Reverse Output Voltage, VOUT:    -0.5 V
- Continuous Output Current, IOUT:  25 mA
- Operating Temperature Range, TA
- Suffix ‘E–’:                     -40°C to +85°C
- Suffix ‘L–’:                     -40°C to +150°C
- Storage Temperature Range:       -65°C to +170°C

## Dimensions Hall Sensor
[[img/DimensionsHallSensor.png]]

## Magnetic Characteristics
[[img/MagneticCharacteristics.png]]

## Electrical Characteristics
[[img/ElectricalCharacteristics.png]]

## Sources
- [Put name here](http://www.ic-on-line.cn/download.php?id=1037584&pdfid=8ED34B6DB441742E2A5251B24A115C0F&file=0038%5Ca3144eua_285941.pdf)
- [Marto Parts](https://www.martoparts.nl/hall-sensor)

## Part of: Indoor driving platform
- [Trello](https://trello.com/c/LgQmqt7q/203-indrpltf-indoor-driving-platform)
- [GitHub](https://github.com/R2D2-2017/R2D2-2017/wiki/Indoor-driving-platform)