### How to connect motor to DRV8825
The NEMA17 can be used with the DRV8825 stepper motor driver. The schematic for the connection can be seen in the picture below:
 
As seen in the schematic the motor can be connected to the A- and B-outputs. The motor has premade connectors that can be connected to the base. This connector converts the 6-pin-output into a 4-pin-output.  Connect two pins that are next to each other and connect this pair of wires to either the A- or B-outputs.

### Example code for DRV8825
To use the DRV8825 to just turn one direction at the same speed the step-pin can be used. The motor can turn two directions. The direction is decided by the dir-pin, when this pin is low the motor turns one way when high the motor turns the other direction. Below is an example of some Arduino IDE code that can be used to let the motor turn in one direction. 

    int pin = 52;
    int pin_1 = 53;

    void setup(){
        pinMode(pin, OUTPUT);
        pinMode(pin_1, OUTPUT);
        //define direction, this doesn't really matter for the example but has to be done
        digitalWrite(pin_1, LOW);
    }

    void loop() {
      	digitalWrite(pin, HIGH);
      	// This is the fassest delay that can be used 
	delay(1);
      	digitalWrite(pin, LOW);  
    }

