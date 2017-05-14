For detecting methane gas the MQ-4 is a good choice. It is cheap and works well. The sensor itself returns a analog voltage that can be converted using an ADC, for more information see [this link](https://github.com/R2D2-2017/R2D2-2017/wiki/Arduino-ADC). The converted value can be used in calculations to get the ppm value of the detected gas. The supply voltage for the sensor is 5 V. If a lower voltage is used, the heathing element inside the sensor will not work correctly and the received values will be incorrect. Other technical specifications can be found [here](https://www.sparkfun.com/datasheets/Sensors/Biometric/MQ-4.pdf) along with data for a conversion formula from resistance to gas concentrations. An example for a conversion from analog values to ppm values can be found below. This example can be found [here](http://www.geekstips.com/mq4-sensor-natural-gas-methane-arduino/) and **has not been tested**. The conversion is for methane only. The example has been programmed in the arduino coding language.

### Calibration

The sensor has to be calibrated. The datasheet recommends using 5000 ppm of methane for the calibration.

### Example conversion code

For calibration with a known concentration you can use the following code.

    /*
    Arduino MQ4 gas sensor - Geekstips.com
     This example is for calculating R0 which is
     the resistance of the sensor at a known concentration 
     without the presence of other gases, or in fresh air
    */
    void setup() {
      Serial.begin(9600); //Baud rate
    }

    void loop() {
      float sensor_volt; //Define variable for sensor voltage
      float RS_air; //Define variable for sensor resistance
      float R0; //Define variable for R0
      float sensorValue; //Define variable for analog readings
      for (int x = 0 ; x < 500 ; x++){
        sensorValue = sensorValue + analogRead(A0); //Add analog values of sensor 500 times
      }
      sensorValue = sensorValue / 500.0; //Take average of readings
      sensor_volt = sensorValue * (5.0 / 1023.0); //Convert average to voltage
      RS_air = ((5.0 * 10.0) / sensor_volt) - 10.0; //Calculate RS in fresh air
      R0 = RS_air / 4.4; //Calculate R0

      Serial.print("R0 = ");
      Serial.println(R0); //Display value of R0
      delay(1000);
    }

The following code can be used to calculate ppm values. The R0 value found by the previous code should be put into the R0 variable in this code.

    int gas_sensor = A0; //Sensor pin
    float R0 = 11.820; //Sensor Resistance in fresh air from previous code

    void setup() {
      Serial.begin(9600); //Baud rate
      pinMode(gas_sensor, INPUT); //Set gas sensor as input
    }
    
    void loop() {
      float sensor_volt; //Define variable for sensor voltage
      float RS_gas; //Define variable for sensor resistance
      float ratio; //Define variable for ratio
      float sensorValue = analogRead(gas_sensor); //Read analog values of sensor
      sensor_volt = sensorValue * (5.0 / 1023.0); //Convert analog values to voltage
      RS_gas = ((5.0 * 10.0) / sensor_volt) - 10.0; //Get value of RS in a gas
      ratio = RS_gas / R0;   // Get ratio RS_gas/RS_air
    
      double ppm_log = (log10(ratio) - b) / m; //Get ppm value in linear scale according to the the ratio value
      double ppm = pow(10, ppm_log); //Convert ppm value to log scale
      Serial.print("PPM methane = ");
      Serial.println(ppm);
    }