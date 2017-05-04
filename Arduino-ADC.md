For a number of modules the Arduino ADC might be needed. The following section will be explaining how to use the ADC on the Arduino using the library made by Wouter van Ooijen. The library can be found [here](https://github.com/huict/TCTI-V1OOPC-15-BASE). It is possible that you get an error involving the compiler telling you that pin_adc is not part of hwlib::target. This is due to the class not beeing in the online hwlib version found in the link. In this case go to [this link](https://github.com/leojenns/touchless-safe-) and use the hwlib folder from that git repository.

To use the ADC you need to create a adc object. After this object has been created, the get() function can be called on that object to get the digital representation of the analog signal received by the arduino. The returned value van range from 0 to 1024. The type of this value is an unsigned int. The code below is an example of what this looks like in code. The example exists out of 2 parts. The object creation part and the part where the value is converted and returned using a function. In object creation you should change the a1 to the actual analog pin your device is attached to (a0 - a11). 

### Code

    auto adc = hwlib::target::pin_adc( hwlib::target::ad_pins::a1 ); //Object creation

    unsigned int value = adc.get(); //Convert and read