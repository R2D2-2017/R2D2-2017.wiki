For detecting LPG (propane with butane) gas the MQ-5 is a good choice. It is cheap and works well. The sensor itself returns a analog voltage that can be converted using an ADC, for more information see [this link](https://github.com/R2D2-2017/R2D2-2017/wiki/Arduino-ADC). The converted value can be used in calculations to get the ppm value of the detected gas. The supply voltage for the sensor is 5 V. If a lower voltage is used, the heathing element inside the sensor will not work correctly and the received values will be incorrect. Other technical specifications can be found [here](https://www.parallax.com/sites/default/files/downloads/605-00009-MQ-5-Datasheet.pdf) along with data for a conversion formula from resistance to gas concentrations. An example for a conversion from analog values to ppm values can be found below. The example has been taken from [this](http://wiki.seeed.cc/Grove-Gas_Sensor-MQ5/) website and **has not been tested**. The conversion is for methane only. The example has been programmed in the arduino coding language.

### Example conversion code

For calibration with a known concentration you can use the following code. Use this code in clean air (no gasses).

    void setup() {
        Serial.begin(9600);
    }
    
    void loop() {
        float sensor_volt;
        float RS_air; //  Get the value of RS via in a clear air
        float R0;  // Get the value of R0 via in H2
        float sensorValue;
    
        /*--- Get a average data by testing 100 times ---*/
        for(int x = 0 ; x < 100 ; x++){
            sensorValue = sensorValue + analogRead(A0);
        }
        sensorValue = sensorValue/100.0;
        /*-----------------------------------------------*/
    
        sensor_volt = sensorValue/1024*5.0;
        RS_air = (5.0-sensor_volt)/sensor_volt; // omit *RL
        R0 = RS_air/6.5; // The ratio of RS/R0 is 6.5 in a clear air from Graph (Found using WebPlotDigitizer)

        Serial.print("R0 = ");
        Serial.println(R0);
        delay(1000);
    }

The following code can be used to calculate ppm values. The R0 value found by the previous code should be put into the R0 variable in this code.

    void setup() {
        Serial.begin(9600);
    }
    
    void loop() {
        float sensor_volt;
        float RS_gas; // Get value of RS in a GAS
        float ratio; // Get ratio RS_GAS/RS_air
        int sensorValue = analogRead(A0);
        sensor_volt=(float)sensorValue/1024*5.0;
        RS_gas = (5.0-sensor_volt)/sensor_volt; // omit *RL
        
        /*-Replace the name "R0" with the value of R0 in the demo of First Test -*/
        ratio = RS_gas/R0;  // ratio = RS/R0
        /*-----------------------------------------------------------------------*/
     
        //Conversion still missing

        Serial.print("sensor_volt = ");
        Serial.println(sensor_volt);
        Serial.print("RS_ratio = ");
        Serial.println(RS_gas);
        Serial.print("Rs/R0 = ");
        Serial.println(ratio);
    
        Serial.print("\n\n");
    
        delay(1000);
    
    }