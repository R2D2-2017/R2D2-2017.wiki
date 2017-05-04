For detecting combustable gasses the MQ-3 is a good choice. It is cheap and can detect a lot of combustable gasses. The sensor itself returns a analog voltage that can be converted using an ADC, for more information see [this link](https://github.com/R2D2-2017/R2D2-2017/wiki/Arduino-ADC). The converted value can be used in calculations to get the ppm value of the detected gas. The supply voltage for the sensor is 5 V. If a lower voltage is used, the heathing element inside the sensor will not work correctly and the received values will be incorrect. Other technical specifications can be found [here](https://www.sparkfun.com/datasheets/Sensors/MQ-3.pdf) along with data for conversions from resistance to gas concentrations. An example for a conversion from analog values to ppm values can be found below. This example can be found [here](https://www.reddit.com/r/arduino/comments/4dy330/basic_breathalyzeralcohol_sensor_with_an_mq3_demo/?st=j293by0d&sh=53234944) and **has not been tested**. The conversion is for alcohol only. Other gasses wil need a different conversion formula. The example itself has been programmed in the arduino coding language.

### Calibration

The sensor has to be calibrated. The datasheet states that the best way to calibrate the sensor is to use 0,4 mg/L alcohol. This should produce readings of about 200 ppm (after conversion). More information about this still needs to be researched.

### Example conversion code

    int mq3GasSensor = A1;
    
    unsigned int analogValue = 0;
    unsigned int humidityAdjustment = 30;
    float analogValueAdjusted = 0;
    float sensorVoltage = 0;

    float resistanceSensor = 0;
    float resistanceRatioAlcohol = 0;
    
    float R0_alc = 9.87;
    float logRatio = 0;
    
    float mg_L = 0;
    float ppm = 0;

    void setup() {
        Serial.begin(9600);
        pinMode(mq3GasSensor, INPUT);
    }
    void loop() {
        analogValue = analogRead(mq3GasSensor);
    
        analogValueAdjusted = (analogValue - humidityAdjustment);
        sensorVoltage = analogValueAdjusted/1024*5.0; // changed code to calculate BAC from max value
        resistanceSensor = (5.0/sensorVoltage-1)*10.0; // resistance of sensor during breath test, RL = 10kohms
        resistanceRatioAlcohol = resistanceSensor/R0_alc; // The ratio of sensor resistance to R0 resistance (0.4mg/L alc)
        logRatio = log(resistanceRatioAlcohol); // natural log of RS_R0 for regression formula
    
        // convert calibrations to measurements
        mg_L = exp(-0.884301169+(-1.489113359*logRatio)); // log-transformed linear regression formula from 25 data points
        ppm = (mg_L/0.4)*220; // mg/L to PPM formula

        Serial.print("analog value: ");
        Serial.println(analogValue);
        Serial.print("mg_L: ");
        Serial.println(mg_L);
        Serial.print("ppm: ");
        Serial.println(ppm);
        delay(3000);
    }