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

We use a (library)[https://github.com/paguz/RPi-RFID] to control the device. In the main we call various functions to interact with a detected RFID tag.

### Communication with the tag
Communicating with the tag requires a couple of steps, as many commands require the tag to be readied with prefacing commands.

First you always need to use the ```MFRC522::PICC_IsNewCardPresent()``` function to check if there's a new card present and preprare it for the follow up command ```MFRC52::PICC_ReadCardSerial()```. This sets the uidByte of the MFRC object which can now be read to see the RFIDs uid.

Once the uid has been received, the block you want to read or write needs to be authenticated using the ```MFRC522::PCD_Authenticate(byte command, byte blockAddr, MIFARE_Key *key, Uid *uid``` function. command is an authentication key provided in the header, blockAddr the block you want to read or write, *key is a pointer to the first element of a byte array of 6 items, on default the tags have 0xFF 6 times as the key. The *uid is a pointer to the MFRC522 objects uid variable.

After authentication you can call ```MFRC522::MIFARE_Read(byte blockAddr, byte *buffer, byte *bufferSize)``` with the blockaddress you want to call, a pointer to the first element of an array of bytes with at least 18 elements and a pointer to a byte containing the bufferSize. The function, just like the others mentioned before returns a status_code to determine if the function worked correctly or what error happened if one happened. Other than that, the function will write the value from the block to the buffer with the last two bytes functioning as CRC.

You can also call ```MFRC522:MIFARE_Write(byte blockAddr, byte *buffer, byte bufferSize)``` which for some reason requires a regular byte for the buffersize rather than a pointer and the buffer needs to be at least 16 elements rather than 18. Besides that the two functions can be called identically. This will write the buffer to the blockAddr.

Once you're done communicating with the tag, be sure to call ```MFRC522::PCD_StopCrypto1()```. This opens the block to be addressed for new communications.

### Example code
As of right now (21-6-2017) the tag can be recognized from the database and we can write and read from the tags, allowing us to write the pin code to the tag and check if the correct pin was entered.
```c++
#define USING_PIN
    std::string ip;
    std::string username;
    std::string password;

    ConfigFileParser factory("database-config.txt");
    factory.loadDatabaseSettings(ip, username, password);

    MySql connection;

    std::cout << "Made connection to the database\n";
    wiringPiSetup();
    wiringPiSPISetup(0, 10000000); // max speed for mfrc522 is 10Mhz
    MFRC522 rfid;
    rfid.PCD_Init();

    // Keypad pinSetup
    const int keypadRow[] = {15, 16, 1, 4};
    const int keypadColumn[] = {8, 9, 7, 2};

    // Keypad objects
    MatrixKeypad keypad(keypadRow, keypadColumn, 4);

    LedController redLed(0);
    LedController greenLed(11);
    DatabaseManager information;
    information.connectTo(ip, username, password);
    information.selectDatabase("R2D2");
    while (true) {
        delay(1000);
        std::cout << "\n\nWaiting for rfid tag: \n";

        if (!rfid.PICC_IsNewCardPresent())
            continue;

        if (!rfid.PICC_ReadCardSerial())
            continue;

        std::string id;
        for (byte i = 0; i < rfid.uid.size; ++i) {
            std::stringstream ss;
            ss << std::hex << (int)rfid.uid.uidByte[i];
            std::string res(ss.str());
            id += res;
            if (i != rfid.uid.size - 1) {
                id += ' ';
            }
        }

        bool inDatabase;
        std::cout << id << " is the presented ID\n";
        if (!information.isCardInDatabase(id)) {
            std::cout << "This ID is in the database\n";
            inDatabase = 1;
        } else {
            std::cout << "This ID is NOT in the database\n";
            inDatabase = 0;
        }

#ifdef USING_PIN
        MFRC522::MIFARE_Key key = {0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF};
        if (1 !=
            rfid.PCD_Authenticate(MFRC522::PICC_CMD_MF_AUTH_KEY_A,
                                  (byte)0x05, &key, &rfid.uid))
            continue;

        // read pincode
        byte bufferSize = (byte)18;
        byte readArray[18] = {0, 0, 0, 0, 0, 0, 0, 0, 0,
                              0, 0, 0, 0, 0, 0, 0, 0, 0};
        rfid.MIFARE_Read((byte)0x05, readArray, &bufferSize);
        std::cout << "Readarray contains: \n";
        for (int i = 0; i < 18; i++) {
            std::cout << (int)readArray[i] << ' ';
        }

        // enter pincode
        std::cout << "\nInput PIN and finish with #\n";
        std::string value = keypad.getString();

        // write pincode
        byte writeArray[16] = {0, 0, 0, 0, 0, 0, 0, 0,
                               0, 0, 0, 0, 0, 0, 0, 0};
        int index = 0;
        for (auto c : value) {
            if (c > 47 && c < 58) {
                int number = c - 48;
                writeArray[index++] = (byte)number;
            }
        }
        rfid.MIFARE_Write((byte)0x05, writeArray, (byte)16);
        std::cout << "Writearray contains: \n";
        for (int i = 0; i < 16; i++) {
            std::cout << (int)writeArray[i] << ' ';
        }

#endif
        rfid.PCD_StopCrypto1();
        if (inDatabase){
            greenLed.blinkLed(3000);
        }
        else{
            redLed.blinkLed(3000);
        }
    }
```

### References
[Datasheet MFRC522](https://www.nxp.com/documents/data_sheet/MFRC522.pdf)

[Datasheet Mifare](http://www.nxp.com/documents/user_manual/066330.pdf)