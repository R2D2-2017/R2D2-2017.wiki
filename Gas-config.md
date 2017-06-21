# Gas config file
This file contains data that will be assigned to variables, that will be used in side of the GAS module. The config.txt file is found on the SD card(that current has a FAT32 filesystem). The file can only be edited by a computer.

# Syntax
Firstly you have to tell the parser that you are sending it a new variabel. This is done with a '@' symbol.
Secondly place the variable name after the '@'symbol without spaces.
Thirdly place a colon behind the variable name again without spaces.
Finally enter the value you want to set the variable to. 

@variableName:value

# example

	@firstNote:880
	@secondNote:698
	@warningThreshold:100
	@dangerThreshold:110
	@isCalibrated:1
	@mq5CalibrationValue:1248
	@measureWaitTime:2000000