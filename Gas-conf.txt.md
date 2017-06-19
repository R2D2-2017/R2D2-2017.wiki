# Gas conf.txt

The Gas module uses the text file conf.txt to tune certain settings. 
In order to be read by the program all variables in the text file should adhere to the following convention:

- Every variable is contained to its own line in the file
- Every line starts with and @ 
- The variable name and its value are separated by a semicolon (:)

Example:
```
@configa:value
@configb:value
@configc:value
```
# Variables

The following variables are used to tune the Gas module:

## firstNote
This sets the frequency of the first node played by the alarm speaker.

It has a minimum value of X and a maximum value of Y.

Example:

```
@firstNote:1000
```

## secondNote

## warningTreshold

## dangerTreshold

## mq5CalibrationValue
The calibration value set

## measureFrequency




