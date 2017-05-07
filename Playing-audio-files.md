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

The installation instructions for libsndfile where found [here](http://stackoverflow.com/questions/13924318/how-to-compile-libsndfile-into-a-project).

### Linux

Installation instructions still unknown.

## Example code

The following example loads a sound file named sound.wav using sndfile and then plays it using the port audio library. The code was found [here](http://stackoverflow.com/questions/379353/what-is-a-lightweight-cross-platform-wav-playing-library).

    #include <iostream>

    #include "sndfile.h"
    #include "portaudio.h"

    SF_INFO fileInfo;

    static int outputCallBack( const void *inputBuffer, void *outputBuffer,
                               unsigned long framesPerBuffer,
                               const PaStreamCallbackTimeInfo* timeInfo,
                               PaStreamCallbackFlags statusFlags,
                               void *userData )
    {
        SNDFILE * file = (SNDFILE *)userData;
    
        sf_read_short(file, (short *)outputBuffer, framesPerBuffer*fileInfo.channels);
        return paContinue;
    }

    void error_check(PaError & err){
        if (err != paNoError){
            std::cerr << "The following error occured: " << Pa_GetErrorText(err) << '\n';
            exit(0);
        }
    }

    void endCallBack(void * data){
        std::cout << "Finished playing\n";
    }

    int main(int argc, char **argv){
        SNDFILE * file;
    
        if (!(file = sf_open("sound.wav", SFM_READ, &fileInfo))){
            std::cerr << "Failed to open file\n";
            exit(0);
        }
    
        PaStream *stream;
        PaStreamParameters outputParameters;
        PaError err = Pa_Initialize();
        error_check(err);
    
    
        outputParameters.device = Pa_GetDefaultOutputDevice();
        if (outputParameters.device == paNoDevice){
            std::cerr << "No output device\n";
            exit(0);
        }
    
        outputParameters.channelCount = fileInfo.channels;
        outputParameters.sampleFormat = paInt16;
        outputParameters.suggestedLatency = Pa_GetDeviceInfo(outputParameters.device)->defaultLowOutputLatency;
        outputParameters.hostApiSpecificStreamInfo = NULL;
    
        /* Open an audio I/O stream. */
        err = Pa_OpenStream(
                            &stream,
                            NULL,
                            &outputParameters,
                            fileInfo.samplerate,
                            paFramesPerBufferUnspecified,
                            paClipOff,
                            outputCallBack,
                            file
                            );
        error_check(err);
    
        err = Pa_SetStreamFinishedCallback(stream, &endCallBack);
        error_check(err);
    
        err = Pa_StartStream( stream );
        error_check(err);
    
        /* Sleep for several seconds. */
        Pa_Sleep(60*1000);
    
        err = Pa_StopStream( stream );
        error_check(err);
    
        err = Pa_CloseStream( stream );
    
        sf_close(file);
    
        err = Pa_Terminate();
        error_check(err);
    
    	return 0;
    }




## Supported formats

So far .wav has been tested using the example code. A more detailed list of supported formats can be found [here](http://www.mega-nerd.com/libsndfile/).