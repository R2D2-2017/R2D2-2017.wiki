Reviewed by Matthijs on 21/06/2017

[Link](https://trello.com/c/YOeVnb3G/207-rfid-rfid-validating-system) to trello board.

## Table of contents
1. [Description](#description)
2. [Required Hardware](#required-hardware)
3. [Setting up the hardware](#setting-up-the-hardware)
4. [Mysql Database and setup](#mysql-database-and-setup)
5. [Decisions made](#decisions-made)
6. [Card detection](#card-detection)
7. [Card encryption]([#card-encryption)
8. [configfileparse](#configfileparse)
9. [Led controller](#led-controller)
10. [Keypad](#keypad)
11. [E2E test](#e2e-test)
12. [Class and activity diagrams](#class-and-activity-diagrams)

## Description
A module that validates a RFID tag ( ISO/IEC 14443 A/MIFARE or NTAG), when held against the reader of a system.
The RFID tag will be compared with known tags in a database hosted in the same network.
As security RSA encryption is used. The primary key is the key on the RFID tag and the secondary key is the key on the database. On a keypad the shared divider is pressed with what the validation can be verified.
If the given tag has a match in the database the system will blink a green LED. In other situations a red LED will be light on.

![Picture of system](https://i.imgur.com/DUhiEkp.jpg)


The system can be used by other systems by calling a function that waits for a RFID card for a certain amount of time. This function returns true or false depending on if the read RFID card has the rights to authorize the request. There is a timeout to make sure you are not waiting infinitely.
## Current state

The current state of the development of this module:
- The RFID card can be detected.
- The Database connection can be established.
- All the different blocks on the RFID can be written and read.
- When detected, the user may be asked to input a pin, which is then written to a block on the RFID and read again to show the user the input.
- Database can send data, like authorized tag IDs.
- Program can read single inputs and strings from the keypad and display the pressed keys on screen

_Last updated on 21/06/2017_

## Required hardware  
- RFID Reader [MFRC522](https://github.com/R2D2-2017/R2D2-2017/wiki/MFRC522-RFID-Sensor)
- Mifare Tag
- [Raspberry Pi](https://github.com/R2D2-2017/R2D2-2017/wiki/Raspberry-Pi)
- Keypad [Parallax 4x4 Matrix Membrane Keypad](https://github.com/R2D2-2017/R2D2-2017/wiki/Parallax-4x4-Matrix-Membrane-Keypad)
- 2 LEDs

## Setting up the hardware 
The instructions for connecting the RFID sensor are listed [here](https://github.com/R2D2-2017/R2D2-2017/wiki/MFRC522-RFID-Sensor). To connect the keypad, you have to connect the 8 pins from the keypad to 8 pins on the Raspberry. These pins are, from RIGHT to LEFT looking at the front of the keypad, WiringPI pin 8, 9, 7, 2, 15, 16, 1, 4, which corresponds to GPIO pins 3, 5, 7, 13, 8, 10, 12, 16. A diagram showcasing the connections on the Raspberry Pi will be added at a later date.


## Mysql Database and Setup

The following sections explain how to install and use the required hardware and software that has been set up for this module.

### Installation of the database

The database stores all the information about authorized RFID cards. A shell script has been created to install MySQL and phpMyAdmin for easy database management. The following instructions will help you install the MySQL database for this project and add the already existing tables. The following pieces of script are meant to be ran on a Raspberry Pi, not on Windows or Mac.

First we start by running a [shell script](https://github.com/R2D2-2017/R2D2-2017/archive/feat-rfid-database.zip). The script can be found in the "R2D2-2017/modules/RFID/Set up database" folder and is called mysql-install.sh. To run it, open a terminal window and type the following commands.

    cd /path/to/R2D2-2017/modules/RFID/Set up database
    chmod +x mysql-install.sh
    ./mysql-install.sh

After that the following things should happen. The system should start installing MySQL and phpMyAdmin. It might ask you for you root password first. It also will ask if you want to install the packages the script is trying to install. Type **Y** and then **enter**. During the installation the first information asked for by the installation program is a root password for the MySQL database. Fill in a password and hit **enter**. It will ask for you to repeat the same password. Make sure you can remember the password because we are going to use it a few more times. After doing that the system should ask you to select a web server to use for the MySQL database. Use the arrow keys to select apache2 and hit the **spacebar** and then **enter**.

The next information the installation should ask for is the common or custom configuration. Use the arrow keys to move to yes to get the common installation. This is all we need for now. It should ask for a password again. The most easy thing to do is to use the same password throughout the whole installation procedure. Type the password from before in and hit **enter**. It should ask you for another password. Do the same again.

The installation will now ask you for a root password. Type in the password we have been using the whole time and hit **enter**. It should now ask you a few questions. Type in the answers to those question and hit **enter** every time.

The answers are as follows:
- Change root password = n
- Remove anonymous users = y
- Disallow remote root login = y
- Remove test database = y
- Reload privilege tables now = y

These settings should make the database a little more secure. 

Once the installation has finished, we have a few more things to do. We need to tell apache2 where the phpmyadmin configuration file is by typing the following commands in the terminal window.

    sudo -i
    echo '#phpmyadmin configuration file' >> /etc/apache2/apache2.conf
    echo 'Include /etc/phpmyadmin/apache.conf' >> /etc/apache2/apache2.conf
    exit

We also need to edit the file /etc/mysql/my.cnf and remove or comment out the following line:

    bind-address = '127.0.0.1'

You can comment it out by putting a '#' in front of it.

### Adding a new user

Due to the fact we disabled remote root access to the database we will have to create a user to use in the c++ code. Do this by typing the following commands in the terminal window.

    mysql -u root -p
    CREATE USER 'username'@'%' IDENTIFIED BY 'password';
    GRANT ALL PRIVILEGES ON *.* To 'username'@'%';
    FLUSH PRIVILEGES;
    EXIT

At this point you should be able to login in to phpMyAdmin and change tables and databases. You should also be able to communicate with the database using the c++ code that has been created. You will have to type the root password for the MySQL database again.

### Importing a table

After setting up MySQL and phpMyAdmin, you should add the table for this project. The first thing to do is to go to "ip-of-raspberrypi/phpmyadmin", in my case this was "192.168.2.20/phpmyadmin", and log in using the R2D2 username and password. You can always figure out the IP address of you Raspberry Pi by typing `ifconfig` in a terminal window and hitting enter. Then search for the interface that is used by you pi, if you are using a network cable this should be eth0. After logging in to phpMyAdmin on the left you should be able to create a new database. Call it "R2D2". Next we import the "R2D2.sql" file. This file can be found in the same folder as the "mysql-install.sh" script. To import a table, just got to import and then select the "R2D2.sql" file. Make sure you have selected the new "R2D2" database. If you do not, you might end up adding the table to the wrong database. After this just hit **start** and the table should be imported. You should now be able to run the code and the code should be able to connect to the database.

### Exporting a table

If any changes are made to the table, you should export it. Especially at the end of a sprint. This should be done because someone else can set up their database using these instructions and have the newest version of the table. The process is very similar to importing a table. First select the database, then hit export. Just leave the settings as they are and hit **start**. Make sure that the RFID table is selected for exporting before you hit start though. Upload the "R2D2.sql" file you downloaded to GitHub and then you are done.

### Code
Before attempting to run the code, you should also follow the install instructions for mysqlcppconn, which can be found [here](https://github.com/R2D2-2017/R2D2-2017/wiki/MySQL-in-cpp)

For the code to work you will need a configuration file in the build folder of the CMake project called "database-config.txt". The following lines should be in this file.

    IP: <the ip of the mysql database>
    USERNAME: <the username of the newly created user>
    PASSWORD: <the password of the newly created user>

The username for this file has been created during setup in the "Adding a new user" chapter. The ip can be found by opening a terminal window on the device running the MySQL server and typing `ifconfig`. Look for your interface and find something called `inet addr:`. The set of numbers after that should be the ip address. Put all that information in the file so it looks like.

    IP: 199.145.2.45
    USERNAME: username
    PASSWORD: password

There should be no spaces in the ip, username and password. The file doesn't have to be uploaded to GitHub.

So far the code can connect to the database and ask for data from the database. This data can be displayed as a string. Another thing it can do is insert data into the database. The class created to do this has error checking for every function that needs it, but also allows the user to change the programs behaviour accordingly when a error has occurred. This has been done so the user has full control over what the next steps for the program are when an error occurs.

The information received from the database can be asked for row by row or all at once. When doing it row by row, you can only ask for a certain column. This is because of the way the [c++ connector library](https://github.com/R2D2-2017/R2D2-2017/wiki/MySQL-in-cpp) has been implemented. The row by row functions also always go to the next row after the function has been ran (as long as there is another row). This also has to do with the way the connector library has been implemented. If you ask for information from a certain column without going to the next row, the connector library throws an error. This only happens when you did not go to the first row. Therefore the function automatically does this.

When retrieving the full result of a query all at once, all the functions for the `sql::ResultSet` type become available. Due to there being no documentation for the MySQL connector library, no documentation can be linked here for the full set of functions for this type. Making the full result set available has been done to make sure you can do whatever the library allows you to do if you need it. This would require you to deal with errors yourself. 

Error checking in the library is being done by a separate private function within the class. This function is supposed to take a lambda with the work to be done in that lambda. The reason it has been done this way is because of the error checking being exactly the same for every other function that needs it. Copy pasting the error checking code does not look good and makes the code harder to read. Therefore the error checking function accepts a lambda and runs the lambda function inside a try catch block. Every other function (within the class) can call the error check function with what that function has to do put inside the lambda.

## Decisions made
Before we began developing this module a couple of decisions needed to be made. For example, a couple of decisions based on platform and what hardware to use needed to be made. There were a couple of options. The options were:
 * Raspberry Pi with WiringPi (Option 1)  
 * Arduino with a OS-driven device (Option 2)  
 * Arduino with WiFi module (Option 3)  

We then looked at whether it is possible to use the option. Then we estimated the amount of work that it is to implement, the performance, the costs for our company, the costs for the customer and if it is easy to work together with other modules. We have put this all in a simple table presented here.
  
| Criteria | Option 1 | Option 2 | Option 3 | Explanation |
| -------- | -------- | -------- | -------- | ----------- |
|Is it possible? (Y/N)|Y|Y|Y|All of the options are viable possibilities|
|Amount of work (1-3 1=low, 3=a lot)|1|1|3|A WiFi module on the Arduino is something very new which requires a lot of work|
|Performance (1-3 1=best, 3=a worst)|1|2|2|The Raspberry Pi has better specifications than a Arduino which rules out the Arduino and makes the Raspberry Pi the winner|
|Costs for company (1-3 1=high, 3=low)|2|3|1|-|
|Costs for customer (1-3 1=high, 3=low)|3|1|2|-|
|Work together with other modules (1-3 1=good, 3=a bad)|1|2|2|Raspberry Pi is easier to combine with another program that can run on it than a Arduino. This is why the Raspberry Pi wins this criterium|

Based on our findings we've concluded that it is the best case to go with a Raspberry Pi. Therefore we will do all development for this module for a Raspberry Pi.

The choice for the keypad was an easy one: It is the most common keypad for microcontrollers / systems-on-a-chip and all of us already owned and used it in the past. It is also very simple to implement.

## Card detection
In this module a MFRC522 RFID reader is used. More information about this RFID sensor can be found in [this wiki page](https://github.com/R2D2-2017/R2D2-2017/wiki/MFRC522-RFID-Sensor). 

To control the RFID reader we use [this](https://github.com/paguz/RPi-RFID) library. Using this library connecting to the RFID, reading it and writing to it is fairly easy. To install this library follow these steps:

>wget http://www.airspayce.com/mikem/bcm2835/bcm2835-1.50.tar.gz

>tar zxvf bcm2835-1.xx.tar.gz

>cd bcm2835-1.xx

>./configure

>make

>sudo make check

>sudo make install

To build:

>g++ MFRC522.cpp Read.cpp -std=+c11 -lbcm2835

The WiringPi and WiringPiSpi libraries have been included. With the inclusion of this library, this module should be able to connect with tags and send and receive data from selected blocks on the tags. 

## Card encryption
For the encryption on the server side, we will trust that the phpMyAdmin will handle that itself. 
For the encryption for the data on the RFID cards, please see the [encryption paragraph](https://github.com/R2D2-2017/R2D2-2017/wiki/MFRC522-RFID-Sensor#encryption) on the MRFC522 page.

## ConfigFileParse

We got a comment from the leads about not putting passwords in code. This is what this class is for. Config files can be created. This class reads them and the files with the passwords are never uploaded. The format of the configuration files has been mentioned in other parts of the wiki. Errors should be caught by the user using const std::exception &. The class handles file opening and closing when the used file is changed.

## Led controller

The main goal of this feature is to give a signal when a RFID card is presented to the card reader. This signal is in the form of a led that turns on/off. During development the decision was made to have the time of the led be variable. This makes it easier to use the led in different places on different timers. For the same reason the pin number for the led was made variable to have easy use for multiple LEDs.  


## Keypad

The keypad is used on this module as an extra security measure. Normally with a RFID reader, when a card is presented to the reader, and the card is correct, access is granted. But in situations where more security is requested the keypad can be included. On each card a PIN-code needs to be put, so that when a card is presented, the PIN can be read from the card. If the PIN matches the value put in by the user, access will be granted. The PIN is currently written to block address 0x05. When a RFID is presented the user is asked for the keypad input. It must receive a string of input ended with a #. The PIN can't be longer than a ```long```. Once written, it immediately reads the value from that same address and puts it on the console to confirm with the user. Afterwards the block is released so it can be used with other communication devices.

## E2E Tests
RFID Card is presented:
- If the system is waiting for an ID card: System detects the RFID Card and puts out its ID to the console.- PASSED
- If the system is not waiting for an ID card: card is ignored, system does not react to it. - PASSED

System tries to read the block 5 of the RFID card:
- After a RFID tag is presented, the system tries to read block 5 and sends the data as debug output to the terminal. - PASSED

Key is pressed on the keypad:
- If the system is not waiting for a keypress: keypress is ignored, system does not react to it. - PASSED
- If key is pressed for a longer amount of time it is counting for one keypress. - PASSED

System is waiting for a pincode and a number key was pressed:
- The system reads the pressed key, prints a message that a key was pressed. Adds the pressed key to a stored variable. - PASSED

System is waiting for a pincode and the '#' key was pressed:
- The system reads the key, ends the user input and tries to write the input into block 5 of the RFID card. - PASSED

System tries to write the pincode to the RFID card
- If the RFID card is held in front of the RFID sensor, the pin code will be written to the card. - PASSED
- If the RFID card is not held in front of the RFID sensor, the system tries to write the code to the card, but fails and continues the program as normal.- PASSED

ID checking:
- If there is a match, the system sends debug output to the terminal to signify that it's recognized and lights up the green led for 3 seconds. The system continue the program by starting to read block 5 of the RFID tag - PASSED
- If there is no match, the system sends debug output to the terminal to signify that it's not in the database and lights up the red led for 3 seconds. The system continues the program by starting reading block 5 of the RFID tag - PASSED

# Class and activity diagrams

[Class diagram](https://trello-attachments.s3.amazonaws.com/58f47d07622e3d38cc87d555/58f865ece9c2eed13490b3aa/200ffcf8dc67fb2b4ef1935b6cbea22b/class_diagram_rfid_final.pdf)  
[Activity-diagram main loop](https://trello-attachments.s3.amazonaws.com/58f47d07622e3d38cc87d555/58f865ece9c2eed13490b3aa/b2f646019d9d8354791a0ab97c4e6a08/activity_D_main_loop.pdf)  
[Activity-diagram communicateWithTag()](https://trello-attachments.s3.amazonaws.com/58f47d07622e3d38cc87d555/58f865ece9c2eed13490b3aa/c0f6fa57a8435c2bd6806c3b9e28606f/activity_diagram_Communicate_with_tag.pdf)  
[Activity-diagram isTagPresent()](https://trello-attachments.s3.amazonaws.com/58f47d07622e3d38cc87d555/58f865ece9c2eed13490b3aa/3161a3aee923163d3c4b92480f1f063e/activity_diagram_isTagPresent.pdf)  
[Activity-diagram mfrcInit()](https://trello-attachments.s3.amazonaws.com/58f47d07622e3d38cc87d555/58f865ece9c2eed13490b3aa/097623db394c20242f252cf1fa80f812/activty_diagram__mfrc_init().pdf)  
[Activity-diagram getKey()](https://trello-attachments.s3.amazonaws.com/58f47d07622e3d38cc87d555/58f865ece9c2eed13490b3aa/48a405fcb2f73f45d4e9e2c285ed00e2/activty_diagram_keypad__getKet().pdf)  