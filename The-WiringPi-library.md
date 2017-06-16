This page explains how to install the WiringPi library on the Raspberry Pi. 
WiringPi is a PIN based GPIO access library written in C for the BCM2835 used in the Raspberry Pi.

## Installation

First check that wiringPi is not already installed. In the terminal, run:

    $ gpio -v

If you get something, then you have it already installed. The next step is to work out if it’s installed via a standard package or from source. If you installed it from source, then you know what you’re doing – carry on – but if it’s installed as a package, you will need to remove the package first. To do this:

    $ sudo apt-get purge wiringpi
    $ hash -r

Then carry on.

If you do not have GIT installed, then under any of the Debian releases (e.g. Raspbian), you can install it with:

    $ sudo apt-get install git-core

If you get any errors here, make sure your Pi is up to date with the latest versions of Raspbian: (this is a good idea to do regularly, anyway)

    $ sudo apt-get update
    $ sudo apt-get upgrade

To obtain the WiringPi library using GIT:

    $ cd
    $ git clone git://git.drogon.net/wiringPi

If you have already used the clone operation for the first time, then

    $ cd ~/wiringPi
    $ git pull origin

Will fetch an updated version then you can re-run the build script below.

To build/install there is a script:

    $ cd ~/wiringPi
    $ ./build

The build script will compile and install it all for you – it does use the sudo command at one point, so you may wish to inspect the script before running it.

### Test installation

If you want to test your installation you can run the following commands:

    $ gpio -v
    $ gpio readall

That should give you some confidence that it’s working OK.

## Pinout

WiringPi uses a different numbering than the board and GPIO numbering. For conversion for the Raspberry Pi 1, you can check the following table.

![WiringPi Pinout](http://wiringpi.com/wp-content/uploads/2013/03/gpio1.png)

## Example code

Blink is the “Hello World” of the GPIO interfacing world. It’s the simplest program and circuit that lets you see something happening. Consider the following C code:

    #include <wiringPi.h>
    int main (void) {
        wiringPiSetup () ;
        pinMode (0, OUTPUT) ;

        while () {
            digitalWrite (0, HIGH) ; delay (500) ;
            digitalWrite (0,  LOW) ; delay (500) ;
        }
    return 0 ;
    }

Then to compile and run, you would enter:

    gcc -Wall -o blink blink.c -lwiringPi
    sudo ./blink

Make sure you add -lwiringPi as a flag to the compile command.