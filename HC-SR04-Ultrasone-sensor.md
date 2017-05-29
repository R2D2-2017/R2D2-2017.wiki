The HC-SR04 ultrasonic sensor uses sonar to detect an object. This economical sensor provides 2cm to 400cm of non-contact measurement functionality with a ranging accuracy that can reach up to 3mm. Each HC-SR04 module includes an ultrasonic transmitter, a receiver and a control circuit.
There are only four pins that you need to worry about on the HC-SR04: VCC (Power), Trig (Trigger), Echo (Receive), and GND (Ground).

![](http://www.robotshop.com/media/catalog/product/cache/7/image/900x900/9df78eab33525d08d6e5fb8d27136e95/h/c/hc-sr04-ultrasonic-range-finder-2.png)

## Specifications
   - Measure Angle : 15°
   - Operating Voltage : 5 VDC
   - Operating Current : 15 mA
   - Ranging Distance : 2cm to 4m
   - 4 pins
   - Trigger input signal : 10uS TTL pulse
   - Echo Output Signal : Input TTL lever signal and the range in
proportion
   - Dimension : 45 x 20 x 15 mm 

## Pin Map  //update
    - VCC       5V Supply
    - Trig      Trigger Pulse Input 
    - Echo      Echo Pulse Output
    - GND       0V Ground 

## Example Code
 
    /*
     VCC to arduino 5v GND to arduino GND
     Echo to Arduino pin 13 Trig to Arduino pin 12
     */
 
    #define trigPin 12
    #define echoPin 13
     
    void setup() 
    {
      Serial.begin (9600);
      pinMode(trigPin, OUTPUT);
      pinMode(echoPin, INPUT);
    }
     
    void loop() 
    {
      int duration, distance;
      digitalWrite(trigPin, HIGH);
      delayMicroseconds(1000);
      digitalWrite(trigPin, LOW);
      duration = pulseIn(echoPin, HIGH);
      distance = (duration/2) / 29.1;
      if (distance >= 200 || distance <= 0)
      {
       Serial.println("Out of range");
      }
      else 
      {
        Serial.print(distance);
        Serial.println(" cm");
      }
      delay(500);
    }

## Sources
   - [Sparkfun](https://www.sparkfun.com/products/13959)
   - [Hobby Electronica](https://www.hobbyelectronica.nl/product/hc-sr04-ultrasone-sensor/?gclid=CjwKEAjwja_JBRD8idHpxaz0t3wSJAB4rXW5uwGd7kwoXHLMn9NjxhUSklHZoE_gLpxa8pjzrKOYvBoChtvw_wcB)