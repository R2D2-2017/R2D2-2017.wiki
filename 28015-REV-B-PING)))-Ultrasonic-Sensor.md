The PING))) ultrasonic sensor provides an easy method of distance measurement. This sensor is perfect for any number of applications that require you to perform measurements between moving or stationary objects.
Interfacing the PING))) to a microcontroller is easy. A single I/O pin is used to trigger an ultrasonic burst and then "listen" for the echo return pulse. The sensor measures the time required for the echo return, and returns this value to the microcontroller as a variable-width pulse via the same I/O pin.

[[img/PingUltraSonic.png]]

## Key Features
   - Provides precise, non-contact distance measurements within a 2 cm to 3 m range
   - Ultrasonic measurements work in any lighting condition, making this a good choice to supplement infrared object detectors
   - Simple pulse in/pulse out communication requires just one I/O pin
   - Burst indicator LED shows measurement in progress
   - 3-pin header makes it easy to connect to a development board, directly or with an extension cable, no soldering required

## Specifications/Details
   - Narrow acceptance angle
   - Supply Voltage – 5 VDC
   - Supply Current – 30 mA typ; 35 mA max 
   - Range: approximately 2 cm to 3 m
   - 3-pin male header with 0.1" spacing
   - Input Trigger – positive TTL pulse, 2 uS min, 5 µs typ. 
   - Echo Pulse – positive TTL pulse, 115 uS to 18.5 ms
   - Echo Hold-off – 750 µs from fall of Trigger pulse
   - Burst Frequency – 40 kHz for 200 µs 
   - Burst Indicator LED shows sensor activity 
   - Delay before next measurement – 200 µs 
   - Dimensions: 22 x 46 x 16 mm
   - Operating temperature range: 0 to 70 °C

## Pin Definitions
    - GND      Ground (Vss)
    - 5V       5 VDC (Vdd)
    - SIG      Signal (I/O pin)

[[img/PingUltraSonicPins.png]]

## Sources
   - [Parallax.com](https://www.parallax.com/product/28015)
   - [Jameco.com (datasheet)](http://www.jameco.com/Jameco/Products/ProdDS/282861.pdf)