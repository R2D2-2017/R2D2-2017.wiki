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

## Example projects

After all everything is installed, it is time to test it. Preferable we do this with cmake as well since using more traditional g++ compilation lines seem to give errors.

### C source files

The first thing we have to do is create a new folder in a directory of your chosing. Then we open a terminal window and use cd /path/to/project/folder to navigate to the folder. After this you can use the command nano main.cpp to create a c source file. In this source file you can put one of the two codes found below. Once this is done type ctrl+o then enter and ctrl+x and then enter to save and close the editor.

Without opencv

    #include <ctime>
    #include <fstream>
    #include <iostream>
    #include <raspicam/raspicam.h>
    #include <unistd.h>
    using namespace std;
     
    int main ( int argc,char **argv ) {
        raspicam::RaspiCam Camera; //Cmaera object
        //Open camera 
        cout<<"Opening Camera..."<<endl;
        if ( !Camera.open()) {cerr<<"Error opening camera"<<endl;return -1;}
        //wait a while until camera stabilizes
        cout<<"Sleeping for 3 secs"<<endl;
        usleep(3000000);//in microseconds = 3 seconds
        //capture
        Camera.grab();
        //allocate memory
        unsigned char *data=new unsigned char[  Camera.getImageTypeSize ( raspicam::RASPICAM_FORMAT_RGB )];
        //extract the image in rgb format
        Camera.retrieve ( data,raspicam::RASPICAM_FORMAT_RGB );//get camera image
        //save
        std::ofstream outFile ( "raspicam_image.ppm",std::ios::binary );
        outFile<<"P6\n"<<Camera.getWidth() <<" "<<Camera.getHeight() <<" 255\n";
        outFile.write ( ( char* ) data, Camera.getImageTypeSize ( raspicam::RASPICAM_FORMAT_RGB ) );
        cout<<"Image saved at raspicam_image.ppm"<<endl;
        //free resrources    
        delete data;
        return 0;
    }

With opencv

    #include <ctime>
    #include <iostream>
    #include <raspicam/raspicam_cv.h>
    using namespace std; 
     
    int main ( int argc,char **argv ) {
        time_t timer_begin,timer_end;
        raspicam::RaspiCam_Cv Camera;
        cv::Mat image;
        int nCount=100;
        //set camera params
        Camera.set( CV_CAP_PROP_FORMAT, CV_8UC1 );
        //Open camera
        cout<<"Opening Camera..."<<endl;
        if (!Camera.open()) {cerr<<"Error opening the camera"<<endl;return -1;}
        //Start capture
        cout<<"Capturing "<<nCount<<" frames ...."<<endl;
        time ( &timer_begin );
        for ( int i=0; i<nCount; i++ ) {
            Camera.grab();
            Camera.retrieve ( image);
            if ( i%5==0 )  cout<<"\r captured "<<i<<" images"<<std::flush;
        }
        cout<<"Stop camera..."<<endl;
        Camera.release();
        //show time statistics
        time ( &timer_end ); /* get current time; same as: timer = time(NULL)  */
        double secondsElapsed = difftime ( timer_end,timer_begin );
        cout<< secondsElapsed<<" seconds for "<< nCount<<"  frames : FPS = "<<  ( float ) ( ( float ) ( nCount )/secondsElapsed ) <<endl;
        //save image 
        cv::imwrite("raspicam_cv_image.jpg",image);
        cout<<"Image saved at raspicam_cv_image.jpg"<<endl;
    }

### CMake lists

For cmake to work we need a CMakeLists.txt file in the same folder as the cpp file. You can do this using nano again. Just type the following command: nano CMakeLists.txt. In this file type the following lines if you did not install opencv

    cmake_minimum_required (VERSION 2.8) 
    project (raspicam_test)
    find_package(raspicam REQUIRED)
    add_executable (main main.cpp)  
    target_link_libraries (main ${raspicam_LIBS})

or the type the following lines if you did install opencv.

    cmake_minimum_required (VERSION 2.8) 
    project (raspicam_test)
    find_package(raspicam REQUIRED)
    find_package(OpenCV)
    IF  ( OpenCV_FOUND AND raspicam_CV_FOUND)
    MESSAGE(STATUS "COMPILING OPENCV TESTS")
    add_executable (main main.cpp)  
    target_link_libraries (main ${raspicam_CV_LIBS})
    ELSE()
    MESSAGE(FATAL_ERROR "OPENCV NOT FOUND IN YOUR SYSTEM")
    ENDIF()

### Building and executing

To build the example type the following commands in the terminal window.

    mkdir build
    cd build
    cmake -D raspicam_DIR= /home/*user*/Downloads/raspicam-x.x.x/build ..
    make
    ./main

The build directory only has to be created once, after that you can make changes to the code, go back in to the build directory and build again. You will have to change the path in the cmake command to the correct path of the build folder from your installation.