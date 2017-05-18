This page explains how to use the [MySQL connector](https://dev.mysql.com/) to make a connection to a MySQL database. The library can be used on windows, mac and linux. 

## Installation

The following sections explain the installation procedure on mac, linux and windows. MySQL connector needs the [boost](http://www.boost.org/) library to work. That means we will have to install that two. The download for the MySQL libary can be found [here](https://dev.mysql.com/downloads/connector/cpp/).

### Windows

On windows we are going to install the library for Microsoft Visual studio. However, the installation procedure will be the same on other IDE's except for the location of different settings we need to set.

First we start with downloading the library using the beforementioned download link. Select windows and 64 bit in the two drop down menus and download the MSI installer. We have to select 64 bit because it looks like there is no 32 bit version of boost. After downloading the library we can install it. Just run the installer we just downloaded.

We are going to install the dynamic library, because the static version seems to give a lot of errors. First we create a new project in visual studio. After this is done we change the build configuration in the toolbar from "Debug" to "Release". After this we open the project properties. Under the **c/c++ / general** section, we are going to add the include directory of the library. This should be located under **C:\Program Files\MySQL\MySQL Connector C++ 1.1.9\include**, unless you installed the library somewhere else. After this we go to **linker / general**. There we are going to add the lib directory. This should be located under **C:\Program Files\MySQL\MySQL Connector C++ 1.1.9\lib\opt**. Do not forget to add the **\opt** at the end. This is where the actual library files are, not the lib folder.

After this the choice can be made for a static or dynamic build. We are going to do the static build. First we go to **linker / input** and there we add "mysqlcppconn.lib" to the **additional dependencies**. After that we go to **c++ / code generation** and we select the right option for runtime. **/MD** for version 1.1.9 and later. **/MT** for version 1.18 and before. The last thing we have to do is copy the mysqlcppconn.dll from the lib\opt folder to the folder where the executable is placed after compilation. 

The microsoft visual studio settings where found [here](https://dev.mysql.com/doc/connector-cpp/en/connector-cpp-apps-windows-visual-studio.html).

Now we still need to install the boost library. First we download the zip file. Unzip it. After this you have a folder with a lot of files. To install boost we need to start by running the bootstrap.bat file. Once this has finished you will find a new b2.exe file in the folder. This can be used to create a folder with an include and lib folder inside it. To do this we open a command prompt (hit start, type cmd and hit enter). After this type the following commands and fill in the first path yourself.

    cd /path/to/boost/folder/with/b2.exe
    b2.exe install --prefix=C:\Boost toolset=msvc

This should create an include and a lib folder inside the C:\Boost directory. If the C:\Boost directory dus not exist it will be created. Now we just have to add the paths to these two folders to the additional library directories and include directories like we did with MySQL connector. If you followed the instructions above the path to the include directory should be **C:\boost\include\boost-1_64** and the path to the lib directory should be **C:\Boost\lib**. After this you can try the example code below.

The boost installation instructions where found [here](https://andres.jaimes.net/718/how-to-install-the-c-boost-libraries-on-windows/).

### Mac osx

On mac osx the installation of MySQL connector is very easy. We start by downloading the library. This can be done at the link found [here](https://dev.mysql.com/downloads/connector/cpp/). Once it is downloaded, just unzip it. You should have a folder with a few files and two folders, the lib and include folders. The next thing to do is to open a terminal window and type the following commands.

    cd /usr/local
    open lib
    open include

This should open two finder windows. Now just copy the content from the lib folder (zip file) to the lib folder on the system. Do the same for the include folder and now only setting up your IDE remains. 

For the IDE the only thing you have to do is add "libmysqlcppconn-static.a" to the linker setting as a library that needs to be linked. Now we still need the boost library. 

First we download the zip file from the [website](http://www.boost.org/). After the download finished, unzip the file, open a terminal window and type the following commands.

    cd /path/to/unzipped/folder
    ./bootstrap.sh
    ./b2 install toolset=darwin

After doing that you should be able to use the library. To get the path right in the first command the most easy thing to do is to drag the folder into the terminal window after typing cd . This should put the correct path in for you. 

### Linux

The installation on linux is very easy. Just open a terminal window and type the following command.

    sudo apt-get install libmysqlcppconn-dev

You might have to type your password. Once that is done you should be able to compile the example code using g++ by adding -lmysqlcppconn.

## Example code

The following example code has been tested in visual studio and worked with a local database (same network but different computer). The example originally came from the [MySQL connector](https://dev.mysql.com/doc/connector-cpp/en/connector-cpp-examples-complete-example-1.html) website. Do not forget to delete the #include "stdafx.h" line. This is a visual studio only include.

    //c++ includes
    #include <iostream>

    //Visual studio only
    #include "stdafx.h"

    //Mysql libraries
    #include "mysql_connection.h"
    
    #include <cppconn/driver.h>
    #include <cppconn/exception.h>
    #include <cppconn/resultset.h>
    #include <cppconn/statement.h>
    
    using namespace std;
    
    int main(void){
        try {
            sql::Driver *driver;
            sql::Connection *con;
            sql::Statement *stmt;
            sql::ResultSet *res;
            
            /* Create a connection */
            driver = get_driver_instance();
            con = driver->connect("ip or url", "username", "password");
            /* Connect to the MySQL test database */
            con->setSchema("database to use");
            
            stmt = con->createStatement();
            res = stmt->executeQuery("SELECT * FROM sometable");
            //use stmt->execute("query"); if you run querys that do not return data
            
            cout << "SQL reply\n\n";
            //go through the rows returned from the query
            while (res->next()) {
            // Access column data by alias or column name
            cout << "Grabbing column by column name ( getString(\"column name\") ):" << res->getString("some column") << endl;
            // Access column data by numeric offset, 1 is the first column
            cout << "Grabbing column 1 from result ( getString(1) ):" << res->getString(1) << endl;
        }
        delete res;
        delete stmt;
        delete con;
            
        } catch (sql::SQLException &e) {
            cerr << " (MySQL error code: " << e.getErrorCode();
            cerr << ", SQLState: " << e.getSQLState() << " )" << endl;
        }
        return 0;
    }