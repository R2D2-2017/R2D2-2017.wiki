For detecting LPG (propane with butane) gas the MQ-5 is a good choice. It is cheap and works well. The sensor itself returns a analog voltage that can be converted using an ADC, for more information see [this link](https://github.com/R2D2-2017/R2D2-2017/wiki/Arduino-ADC). The converted value can be used in calculations to get the ppm value of the detected gas. The supply voltage for the sensor is 5 V. The heather on this gas sensor needs a 5 V signal for 60 seconds and then 1.4 v for 90 seconds. During those 90 seconds of lower voltages the analog values can be read. Other technical specifications can be found [here](https://www.sparkfun.com/datasheets/Sensors/Biometric/MQ-7.pdf) along with data for a conversion formula from resistance to gas concentrations. The sensor needs to be wired up in the way specified on this [MQ-135 wiring example](http://wiring.org.co/learning/basics/airqualitymq135.html) page. The page is meant for the MQ-135 but it is the same for the MQ-7.


An example for a conversion from analog values to ppm values can be found below. The example has been taken from [this]() website and **has not been tested**. The conversion is for methane only. The example has been programmed in the arduino coding language.

### Example conversion code

For calibration with a known concentration you can use the following code. Use this code in clean air (no gasses).

    Still trying to find the code

The following code can be used to calculate ppm values. The R0 value found by the previous code should be put into the R0 variable in this code.

    Still trying to find the code