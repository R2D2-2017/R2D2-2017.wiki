For a number of modules the Arduino ADC might be needed. The following section will be explaining how to use the ADC on the Arduino using the library made by Wouter van Ooijen. The library can be found here: https://github.com/huict/TCTI-V1OOPC-15-BASE.

To use the ADC you need to create a adc object. After this object has been created, the get() function can be called on that object to get the digital representation of the analog signal received by the arduino. The returned value van range from 0 to 1024. The type of this value is an unsigned int. The code below is an example of what this looks like in code.

## Code

auto adc = ..... //Object creation (this part is still unknown) 

unsigned int value = adc.get(); //convert and read

unsigned int val;