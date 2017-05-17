# KY 003 Hall sensor
A Hall Sensor is a sensor that measures magnetic fields. This can be very usefully for testing wheel rotation. You can put a magnet on a wheel and than measure how many times it has passed you in a minute. Whit the data you get from that you can calculate the number of rotations the wheel made.

[[img/233434153.jpg]]

## What is the hall effect

When a electrical current go's thru matter it moves electrons in a almost straight line (shown as blue dots).
If you place matter in a magnetic field than the electrons will move towards that magnetic flied (the Lorentz force).
This force causes the electrons to deviates from the straight line. This causes there will be more electrons on the left than the right for example. The difference in current is measurable.

[[img/hall-effect-animation.gif]]


Power 5V

 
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
        // LED on:   
        digitalWrite(ledPin, HIGH); 
      } 
      else {
        // LED off:
        digitalWrite(ledPin, LOW);
      }
    }