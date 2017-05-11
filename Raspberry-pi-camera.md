The following sections wil explain how to install and use a Raspberry Pi camera. For this we are going to use the [RaspiCam](https://www.uco.es/investiga/grupos/ava/node/40) library. It can be used on a Raspberry Pi to view the video feed from a Raspberry Pi compatible camera. Everything in the following sections has not been tested yes.

## Installation
### OpenCV

This installation step is not required, but could is recommended because it makes sure you can use multi-core processing. OpenCV can be downloaded [here](http://opencv.org/releases.html). 

### RaspiCam
The download page for the libary can be found [here](https://sourceforge.net/projects/raspicam/files/?). After this library has been downloade to the Raspberry Pi, you can open a terminal window and type the following commands. 

    cd /path/to/.tgz file
    tar xvzf raspicamxx.tgz
    cd raspicamxx
    mkdir build
    cd build
    cmake ..
    make
    sudo make install
    sudo ldconfig

You will need to enter your password with the last two commands. 