The following sections wil explain how to install and use a Raspberry Pi camera. For this we are going to use the [RaspiCam](https://www.uco.es/investiga/grupos/ava/node/40) library. It can be used on a Raspberry Pi to view the video feed from a Raspberry Pi compatible camera. The pieces of code in the following sections have not been tested, the installations have been.

## Installation

The following two sections will explain the installations procedure of opencv (optional) and raspicam. The commands mentioned for the installation assume you download all the files to the Downloads folder.

### OpenCV

This installation step is not required, but is recommended because it makes sure you can use multi-core processing with raspicam. The following installations instructions where found [here](http://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html). 

First we have to download some packages. To do this, open a terminal window and type the following commands. The first two are not required but are recommended to make sure everything is up to date.

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install build-essential
    sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev

Next we will have to [download](http://sourceforge.net/projects/opencvlibrary) the latest version of opencv. After this you can open a terminal command and type the following commands. Do not forget the .. at the end of the last command otherwise you will receive errors.

    cd Downloads
    unzip opencv-x.x.x.zip
    cd opencv-x.x.x.zip
    mkdir release
    cd release
    cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local ..
    make
    sudo make install

The make command will take very long and you password will be needed for the last command. After this opencv should be installed. You will also have to replace the xxx in the first few commands with the version number from your opencv version.

### RaspiCam

The download page for the libary can be found [here](https://sourceforge.net/projects/raspicam/files/?). After this library has been downloaded to the Raspberry Pi, you can open a terminal window and type the following commands. 

    cd Downloads
    unzip raspicam-x.x.x.zip
    cd raspicam.x.x.x
    mkdir build
    cd build
    cmake ..
    make
    sudo make install
    sudo ldconfig

You will need to enter your password with the last two commands. The installation instructions for raspicam can be found on the website linked in the first section of this wiki page.

## Example codes

After all everything is installed, it is time to test it. Preferable we do this with cmake as well since using more traditional g++ compilation lines seem to give errors.

The first thing we have to do is create a new folder in a directory of your chosing. Then we open a terminal window and use    cd /path/to/project/folder to navigate to the folder. 