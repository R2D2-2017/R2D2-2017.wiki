# Mifare Classic Card
## Table of Contents
* [General](#general)
* [Commands](#commands)   
* [References](#references)      

## General
The cards that are used in the [RFID Module](https://github.com/R2D2-2017/R2D2-2017/wiki/%5BRFID%5D-RFID-validating-system) are Mifare Classic cards. In this wiki page there will be an explanation of the different commands that can be used with the Mifare Classic cards. This can be found in the section [commands](#commands).
![Mifare Classic Cards](http://dubaileadingtech.com/image/cache/data/jaycon_systems_white_rfid_card_125khz-500x500.jpg)

## Commands
The commands on the Mifare Classic are initiated by the reader. In case of this project it is this [reader](https://github.com/R2D2-2017/R2D2-2017/wiki/MFRC522-RFID-Sensor). After Power-On Reset (POR) the card answers to a request REQA or wakeup WUPA command with the answer to request code.

### Authentication
The Mifare Classic has an anticollision loop. In this loop the identifier is read. This identifier is the 7-byte UID (Unique Identification). If there are more than 1 card in the operating field of the reader they van be distinguished by this identifier. One card can be selected and the others will return to their idle state.

With the select card command the reader selects one individual card for authentication and memory related operations. The card returns the Select AcKnowledge (SAK) code which determines the type of the selected card.

When a card is selected the reader specifies a memory location of the following memory access and a corresponding key is used for the three pass authentication procedure. When this authentication is successful all commands and responses are encrypted.

### Different commands
In this table there is an overview of all the commands, abbreviations, their codes, arguments, responses and when it is possible to send certain commands. Section 3.3 of [this database](http://www.nxp.com/documents/user_manual/066330.pdf)

|Command|Abbreviation|Code|Argument|Response|Possible After|
|-------|------------|----|--------|--------|--------------|
|Request ALL|ATR|52|None|Tag Type (ATQ)|card's POR[1], HALT, communication failure|
|Request IDLE|ATR|26|None|Tag Type (ATQ)|card's POR, communication failure|
|Anticollision|AC|93, 95, 97|(optional parts of the card's serial number)|(rest of) card's serial number|ATR, AC|
|Select|SEL|93, 95, 97|Card serial number|Answer to select (ATS)|ATR, AC|
|Authentication|AUT|60, 61|Block address|Acknowledge|SEL, AUT, RD, WR, TRANS|
|Read|RD|30|Block address|16 byte data block|AUT, RD, WR, TRANS|
|Write|WR|A0|Block address and 16 byte data block|Acknowledge|AUT, RD, WR, TRANS|
|Decrement|DEC|C0|Block address and 4 byte value|Acknowledge|AUT, RD, WR, TRANS|
|Increment|INC|C1|Block address and 4 byte value|Acknowledge|AUT, RD, WR, TRANS|
|Restore|REST|C2|Block address and 4 byte dummy value|Acknowledge|AUT, RD, WR, TRANS|
|Transfer|TRANS|B0|Block address|Acknowledge|DEC, INC, REST|
|Halt|HALT|50|Dummy address|None|SEL, AUT, RD, WR, TRANS|

[1] Power-On Reset

## References
[Datasheet Mifare Classic](http://cache.nxp.com/documents/data_sheet/MF1S50YYX_V1.pdf)