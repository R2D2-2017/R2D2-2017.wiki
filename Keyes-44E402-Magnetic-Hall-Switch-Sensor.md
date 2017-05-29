The Keyes Hall Sensor provides an easy way to measure magnetism. Whenever a magnet moves past this sensor, it can detect it. When the switch detects a magnet, it will pull it's output pin low.
The Hall Effect sensor works on the principle of the Hall Effect, which states that whenever a magnetic field is applied in a direction perpendicular to the flow of electric current in a conductor, a potential difference is induced. This voltage can be used to detect whether the sensor is in the proximity of a magnet or not. A controller like Arduino can detect this voltage change through its interrupt pin and determine whether the magnet is near the sensor or not.

![](http://www.invisible-works.com/wp01/wp-content/uploads/2016/09/IMG_4510a.jpg)

## Specifications
   - Model : KY-003
   - Operating Voltage : 5 VDC
   - Supply Voltage, VCC : 28 V
   - Reverse Battery Voltage, VRCC : -35 V
   - Magnetic Flux Density, B : Unlimited 
   - Output OFF Voltage, VOUT : 28 V 
   - Reverse Output Voltage, VOUT : -0.5 V 
   - Continuous Output Current, IOUT : 25 mA 
   - Operating Temperature Range : -40°C to 85°C 
   - Storage Tempereture Range : -65°C to 170°C
   - Length : 19mm
   - Width : 15mm

## Features
   - 4.5 V to 24 V Operation ... Needs Only An Unregulated Supply
   - Open-Collector 25 mA Output ... Compatible with Digital Logic
   - Reverse Battery Protection
   - Activate with Small, Commercially Available Permanent Magnets 
   - Solid-State Reliability
   - Small Size
   - Resistant to Physical Stress

## Pin Map
    - s      Analog Output
    - Mid    Supply ( 5V )
    - -      Ground

![](https://301o583r8shhildde3s0vcnh-wpengine.netdna-ssl.com/wp-content/uploads/2014/11/sensor.png)

## Example Code

    /*
    Arduino Hall Effect Sensor Project
    by Arvind Sanjeev
    */
    
    
     volatile byte half_revolutions;
     unsigned int rpm;
     unsigned long timeold;
     void setup()
     {
       Serial.begin(115200);
       attachInterrupt(0, magnet_detect, RISING);//Initialize the intterrupt pin (Arduino digital pin 2)
       half_revolutions = 0;
       rpm = 0;
       timeold = 0;
     }
     void loop()//Measure RPM
     {
       if (half_revolutions >= 20) { 
         rpm = 30*1000/(millis() - timeold)*half_revolutions;
         timeold = millis();
         half_revolutions = 0;
         //Serial.println(rpm,DEC);
       }
     }
    void magnet_detect()//This function is called whenever a magnet/interrupt is detected by the arduino
     {
       half_revolutions++;
       Serial.println("detect");
      }

## Sources
   - [Green Electronic Store](http://www.greenelectronicstore.com/sensors/176-keys-44e402-magnetic-hall-switch-sensor.html)
   - [Diyhacking](https://diyhacking.com/arduino-hall-effect-sensor-tutorial/)