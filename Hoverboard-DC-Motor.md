# Hoverboard motors
## Introduction/Research summary
As research for module CARRIER we took apart a self-balancing-board or hoverboard to see what engines it used. 
Since testing of the hoverboard showed that it's pushing capacity far exceeded the platform's weight goal.
(Engineer Nicky piloted it and succesfully pushed a Citroën C4 in first gear, for 30 meters with a speed of 8km/hr)
We knew that these engines would suffice for the Carrier module.

After opening up the Hoverboard we (David J and Nicky), found that instead of a Motor and wheel configuration with or without gearbox, the hoverboard used a motor integrated in the wheel, this was an extremely welcome result as the alternative would require making/designing specialised gearbox assemblies and axles/wheel mounts.
Whereas these engines can be easily mounted to the frame and wired up to existing hardware.

![The motorwheel](https://www.hoverboardvoordeel.nl/wp-content/uploads/2017/05/Motorwiel.jpg)
![The opened up hoverboard](https://hackadaycom.files.wordpress.com/2016/06/hoverboard-featured.jpg)

## Specifications
- Diameter: 8 Inch
- Wheight: +-1.5 kg
- Max power usage: 350 Watts

## Usage
The engines can be controlled via a custom serial connection which sends 9 bytes (9 payload bytes no signing or parity).
A library for this can be found  [here](https://github.com/addibble/SoftwareSerial9)

## Example code

    #include <SoftwareSerial9.h>
    
    #define MOSI 11
    #define MISO 12
    #define TX MOSI
    #define RX MISO
    #define LEDPIN 13
    
    SoftwareSerial9 mySerial(RX,TX);
    
    void setup() {
      mySerial.begin(26315);
      Serial.begin(115200);
    }
    
    char c = ' ';
    signed int sp=0;
    
    void loop() {
      Serial.println(c);
      if(c == ' ') {
        sp=0;
      } else if(c == 'q') {
        sp -= 10;
      } else if(c == 'w') {
        sp += 10;
      } else if(c == '2') {
        sp += 100;
      }  else if(c == '1') {
        sp -= 100;
      }
      Serial.print("speed ");
      Serial.println(sp);
      Serial.print(" low byte ");
      Serial.print((sp & 0xFF), HEX);
      Serial.print(" high byte ");
      Serial.println((sp >> 8) & 0xFF, HEX);
      do {
          mySerial.write9(256);
          mySerial.write9(sp & 0xFF);
          mySerial.write9((sp >> 8) & 0xFF);
          mySerial.write9(sp & 0xFF);
          mySerial.write9((sp >> 8) & 0xFF);
          mySerial.write9(85);
          delayMicroseconds(300);
      } while(!Serial.available());
      c=Serial.read();
    }

## Sources/Interesting reads
- (http://drewspewsmuse.blogspot.nl/2016/06/how-i-hacked-self-balancing-scooter.html)
- (http://hackaday.com/2016/06/10/reverse-engineering-hoverboard-motor-drive/)
- [Example arduino sketch](https://github.com/addibble/HoverboardController/blob/master/controller/controller.ino)
- [The SoftwareSerial9 Lib](https://github.com/addibble/SoftwareSerial9)
- [Where to buy (1 day delivery in NL)](https://www.hoverboardvoordeel.nl/product/hoverboard-motor-wiel/)

