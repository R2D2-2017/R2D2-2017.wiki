The next sections gives a detailed description on how to play audio files using a linux or windows. The provided code has been tested. This way of playing audio files dus not support Arduino, only machines with an windows, linux or Mac based os.

## Libraries used

To get this to work you will need two libraries. The first one is [portaudio](http://portaudio.com). This provides  a interface that plays whatever you put inside the buffer. The second one is called [libsndfile](http://www.mega-nerd.com/libsndfile/). This provides the code to load audio files, get their channel count and much more.

## Installation

The next section wil explain how to install both libraries on Windows, Mac and Linux. For all three you will first have to download the libraries from the websites mentioned in the previous section.

### Windows

Installation instructions still unknown.

### Mac

After downloading the files, open terminal, navigate to the folder you downloaded the files to using cd <path-to-folder> and type the following commands. Make sure you change the filenames in the commands to the correct filenames. You will need to type your password for some of the commands.

    tar xopf pa_stable_v190600_20161030.tar
    cd portaudio
    ./configure && make && sudo make install
    cd ..
    tar xopf libsndfile-1.0.28.tar
    cd libsndfile-1.0.28
    ./configure --prefix=$HOME/local
    make && sudo make install

To use the libraries in a project with an IDE of your choosing. You wil have to add the libraries to the linker settings. This can be done by going into the project settings after creating the project. Finding the linker options. There should be a libraries option where you can add the following two libraries: libportaudio.a and libsndfile.a. After doing this you can get yourself a sound file you want to play and test the example code. 

You might need to edit some environment variables if it still dus not work. This can be done by typing another line in the terminal window.

    export PATH = $PATH:/usr/local/lib
    export LD_LIBRARY_PATH=$HOME/local/lib

### Linux

Installation instructions still unknown.

## Example code

The following example loads a sound file named sound.wav using sndfile and then plays it using the port audio library. 



## Supported formats

So far mp3 and wav have been tried using the example code. The mp3 format did not work but the wav format did. A more detailed list of supported formats can be found [here](http://www.mega-nerd.com/libsndfile/)