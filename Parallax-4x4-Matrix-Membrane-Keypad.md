# 4x4 Matrix Membrane Keypad (#27899)  
## General  
This Keypad was designed to provide a simple interface for humans to interact with a system for a low price. It is ultra-thin, easy to interface to any microcontroller and has an adhesive backing for easy mounting for a variety of applications.

## Technical specs  
- Maximum Rating: 24 VDC, 30 mA  
- Interface: 8-pin access to 4x4 matrix  
- Dimensions: Keypad: 2.7 x 3.0 in (6.9 x 7.6 cm) Cable: 0.78 x 3.5 in (2.0 x 8.8 cm)  
- Operating temp range: 32 to 122 °F (0 to 50 °C)

## Functionality  
Every column and row is connected to 1 of the 8 output pins as shown in the image below.  
![Keypad Connections](http://i.imgur.com/vShpka0.png)  
Each of the 16 keys has a button underneath it with 1 end connected to 1 row, and the other end connected to 1 column.  
In order for the microcontroller to determine which button is pressed, it first needs to pull each of the
four columns (pins 1-4) either low or high one at a time, and then poll the states of the four rows
(pins 5-8). Depending on the states of the columns, the microcontroller can tell which button is pressed.

### Example code
The program loops through all columns and sets their value to 0. It also loops through all rows to check which row outputs a low signal. This row is set as the activeRow.

    for (int currentCol = 0; currentCol < colSize; currentCol++) {
        pinMode(column[currentCol], OUTPUT);
        digitalWrite(column[currentCol], 0);
        for (int currentRow = 0; currentRow < rowSize; currentRow++) {
            pinMode(row[currentRow], INPUT);
            pullUpDnControl(row[currentRow], PUD_UP);
            if (digitalRead(row[currentRow]) == 0) {
                activeRow = currentRow;
            }
        }
    }

Knowing which row is the active one, it doesn't have to loop through all of them. It just loops through the columns, but instead of just setting the activeColumn, it immediately returns the given key by calling keypad with the activeRow and the currentRow in the loop. With this return statement it jumps out of the loop to avoid unnecessary loops.

    pinMode(row[activeRow], OUTPUT);
    digitalWrite(row[activeRow], 0);
    for (int currentCol = 0; currentCol < colSize; currentCol++) {
        pinMode(column[currentCol], INPUT);
        pullUpDnControl(column[currentCol], PUD_UP);
        if (digitalRead(column[currentCol]) == 0) {
            return keypad[activeRow][currentCol];
        }
    }

If no key was found, the program will return the char 'h' instead to signify no key was pressed.

    return 'h';