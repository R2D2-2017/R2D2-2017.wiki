# MFRC522 RFID Sensor
## Table of Contents  
* [General](#general)  
* [Features](#features)  
* [Connecting](#connecting)  
* [Code](#code) 
* [References](#references)  


## General
The MFRC522 RFID sensor is a low-budget RFID sensor that is perfect for this project. It has all the functionalities we need. In this wiki page we will go over the basics of this sensor. How to connect it and how to control it.

![Picture MFRC522](http://projectshopbd.com/wp-content/uploads/2014/12/RFID-RC5221.jpg)

The MCRF522 supports the following protocols: ISO/IEC 14443 A/MIFARE and NTAG. It supports MF1xxS20, MF1xxS70 and MF1xxS50 products. The MFRC522 supports contactless communication and uses MIFARE higher transfer speeds up to
848 kBd in both directions.

Host interfaces that are provided are:
* SPI
* UART
* I2C

## Features
The MFRC522 contains the following features:
* Highly integrated analog circuitry to demodulate and decode responses
* Buffered output drivers for connecting an antenna with the minimum number of external components
* Supports ISO/IEC 14443 A/MIFARE and NTAG
* Typical operating distance in Read/Write mode up to 50 mm depending on the antenna size and tuning
* Supports MF1xxS20, MF1xxS70 and MF1xxS50 encryption in Read/Write mode
* Supports ISO/IEC 14443 A higher transfer speed communication up to 848 kBd
* Supports MFIN/MFOUT
* Additional internal power supply to the smart card IC connected via MFIN/MFOUT
* Supported host interfaces
   * SPI up to 10 Mbit/s
   * I2C-bus interface up to 400 kBd in Fast mode, up to 3400 kBd in High-speed mode
   * RS232 Serial UART up to 1228.8 kBd, with voltage levels dependant on pin voltage supply
* FIFO buffer handles 64 byte send and receive
* Flexible interrupt modes
* Hard reset with low power function
* Power-down by software mode
* Programmable timer
* Internal oscillator for connection to 27.12 MHz quartz crystal
* 2.5 V to 3.3 V power supply
* CRC coprocessor
* Programmable I/O pins
* Internal self-test

## Connecting
In this paragraph we will go over how to connect the MFRC522 RFID sensor with a Raspberry Pi.
The picture will give an example but we will also present to you a table with an overview.
![Wiring the MFRC522 to Raspberry Pi 2](https://i.stack.imgur.com/pXzYv.png)

The following table will give an overview of how to connect the different pins. On the left are the pins of the MFRC522 and on the right the corresponding Raspberry Pi 2 pin where it needs to connect to.

| MFRC522       | Raspberry Pi 2   |  
| :-----------: | :--------------: |  
| SS            | GPIO 08 (Pin 24) |  
| Clock         | GPIO 11 (Pin 23) |  
| MOSI          | GPIO 10 (Pin 19) |  
| MISO          | GPIO 09 (Pin 21) |  
| GND           | Ground           |  
| Reset         | GPIO 25 (Pin 22) |  
| 3.3V          | 3.3V DC Power    |  

## Code

All the code that is presented comes from our self-made MRFC522 library. We would like to refer to the doxygen documentation for more information on this library. The most basic functions are presented here.

### Reading a register
The size of the answer array is 2 because of the way the MRFC522 returns messages via SPI.

(Table 6 of section 8.1.2.1 on the [datasheet](https://www.nxp.com/documents/data_sheet/MFRC522.pdf))

When the request to read is sent, the SPI function first returns an empty result and only on the second SPI
clock it gives its answer. This results in the data that has been read from the register being stored in the second slot of the answer.
```c++
unsigned char Mfrc522::readRegister(unsigned char address){
    unsigned char data[2];
    data[0] = 0x80 | (address<<1); //Setting address byte for reading
    wiringPiSPIDataRW(0, data, 2);
    return data[1];
}
```

### Writing to a register

Two bytes of data are sent to comply with the write protocol of the MFRC522.

(Table 7 of section 8.1.2.2 on the [datasheet](https://www.nxp.com/documents/data_sheet/MFRC522.pdf))

The first byte being the address of the register that is being written to, the second the value of bits you want to configure the register as. Keep in mind this overwrites all bits currently in the register.

```c++
void Mfrc522::writeRegister(unsigned char address, unsigned char value){
    address <<= 1;
    unsigned char data[2] = {address, value}; // clearing address byte for writing
    wiringPiSPIDataRW (0, data, 2);
}

void Mfrc522::writeRegister(unsigned char address, unsigned char * value, unsigned int len){
    for(unsigned int i = 0;i<len; i++){
      writeRegister(address, value[i]);
    }
}
```

### Setting and clearing register masks
```c++
//for setting bits
void Mfrc522::setRegisterBitMask(unsigned char address, unsigned char mask){
    unsigned char buffer = readRegister(address);
    writeRegister(address, buffer|mask);
}

//for resetting bits
void Mfrc522::clearRegisterBitMask(unsigned char address, unsigned char mask){
    unsigned char buffer = readRegister(address);
    buffer &= (~mask);
    writeRegister(address, buffer);
}
```

### Communication with the tag
Communication with the tag is done by using the function that is presented further down this paragraph. This function can read and write data to the tag, however you can also just write to the tag without reading it. To write to the tag nullptr can be passed as the receiveData parameter.
For only sending data you can use the following code.
```c++
communicateWithTag(command, sendData, lenOfSendData, nullptr, 0)
```
If one wishes to read and write to the tag:
```c++
communicateWithTag(command, sendData, lenOfSendData, receiveData, lenOfReceiveData);
```
The first element of sendData should be the command that will be executed by the rfid tag.
A list of all commands for mifare classic tags can be found at page 16 in [this](https://www.google.nl/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwi23K60opXUAhVEIVAKHWM-DmUQFggvMAA&url=http%3A%2F%2Fwww.nxp.com%2Fdocuments%2Fuser_manual%2F066330.pdf&usg=AFQjCNGzcHwcNdVgIlNVpZ1TmAZwnzv8nw&sig2=vffxl6lk_OI4_-99ejz6Cw) document.

```c++
unsigned char Mfrc522::communicateWithTag(unsigned char command,
                            unsigned char * sendData, 
                            unsigned int sendDataLen,
                            unsigned char * receiveData,
                            unsigned int receiveDataLen){
    
    writeRegister(commandReg, idle);		// Stop any active command.
    writeRegister(comIrqReg, 0x7F);			// Clear all seven interrupt request bits
    setRegisterBitMask(FIFOLevelReg, 0x80);     // flush the buffer
    writeRegister(FIFODataReg, sendData, sendDataLen);	// Write sendData to the FIFO
    writeRegister(commandReg, command); 
    
    if(command == transceive){
        setRegisterBitMask(bitFramingReg, 0x80);
    }
    int i = 100000;
    while(1){
        unsigned char n = readRegister(comIrqReg);	
        if(n & 0x30){
            break; // Tag found
        }
        else if(n & 0x01){	
            return statusTimeout; // no Tag found
        }
        if(--i == 0){	
            return statusError; // something went wrong. Is the mfrc522 connected properly?
        }
    }
    if(receiveData){ // if receiveData is not NULL
        unsigned int recievedLen = readRegister(FIFOLevelReg);
        if(receiveDataLen >= recievedLen){ // does the data fit in the given container?
            for(unsigned int i = 0;i < recievedLen;i++){
                receiveData[i] = readRegister(FIFODataReg); // copy data
            }
        }
    }
    return statusOk;   
}
```

### Tag detection
This function checks whether a tag is present based on an idle call. The idle call is sent using the 'communicateWithTag' function. Based on what the 'communicateWithTag' function returns, the 'isTagPresent' returns a 1 or a 0 . With 1 meaning that a tag is present, and 0 meaning that there is no idle tag.

```c++
bool Mfrc522::isTagPresent(){
    writeRegister(bitFramingReg, 0x07);
    
    unsigned char data[1];
    data[0] = mifareReqIdle; // first element is the command to send to the tag. Here we request every tag that is in idle
    
    unsigned char status = communicateWithTag(transceive, data, 1, nullptr, 0);

    if(status == statusOk){
        return 1;
    }
    return 0;
}
```
### Encryption
The MRFC522 has a built in encryption tool. To use this tool, one needs to shift the fourth (bit #3) bit of the Status2Register to 1. This can only be done after a card has been authenticated by the so called MFAuthent command. To do this, you need to shift the 1110 half-byte into the command register, after you have made sure to have put 12 bytes into the FIFO of the chip, consisting of:
* Authentication command code (60h, 61h)
* Block address
* Sector key byte 0
* Sector key byte 1
* Sector key byte 2
* Sector key byte 3
* Sector key byte 4
* Sector key byte 5
* Card serial number byte 0
* Card serial number byte 1
* Card serial number byte 2
* Card serial number byte 3

If anything has gone wrong in the process, the ProtocolErr bit is set to 1 in the ErrorRegister.

For further reference, please check paragraph 9.3.1.9 and 10.3.1.9.

### Example code
As of right now (29-05-2017) the main program is pretty bare. It can successfully notice when a tag is present using our own made library. This is how the main is setup:
```c++
#include <iostream>

#include <wiringPi.h>
#include <wiringPiSPI.h>

#include "mfrc522.hh"

int main(int argc, char **argv) {
    wiringPiSetup();
    wiringPiSPISetup(0, 10000000);//max speed for mfrc522 is 10Mhz
    Mfrc522 rfid;
    rfid.init();
    while(true){
        if(rfid.isTagPresent()){
	    std::cout<<"hello tag"<<std::endl;
	}
    }
  return 0;
}

```

### References
[Datasheet MFRC522](https://www.nxp.com/documents/data_sheet/MFRC522.pdf)