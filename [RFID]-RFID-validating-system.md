## Mysql Database

The database stores all the information about authorized rfid cards. A shell script has been made to install mysql and phpmyadmin for easy database management. The following instructions will help you install the mysql database for this project and add the already existing tables. The following pieces of script are meant to be ran on a raspberry pi, not a windows pc or Mac. It might also work on other Linux machines.

First we start by running a shell [script](https://github.com/R2D2-2017/R2D2-2017/archive/feat-rfid-database.zip). The script can be found in the "R2D2-2017/modules/RFID/Set up database" folder and is called mysql-install.sh. To run it, open a terminal window and type the following commands.

    cd /path/to/R2D2-2017/modules/RFID/Set up database
    chmod +x mysql-install.sh
    ./mysql-install.sh

After that the following things should happen. The system should start installing a couple of things and might ask you for you root password first. It also will ask if you want to install the packages the script is trying to install. Type *Y* and then *enter*. During the installation the first thing asked for by the installation program is a root password for the mysql database. Fill in a password and hit *enter*. It will ask for you to repeat the same password. Make sure you can remember the password because we are going to use it a few more times. After doing that the system should ask you to select a web server to use for the mysql database. Use the arrow keys to select apache2 and hit the *spacebar* and then *enter*.

The next thing the installation should ask for is the common or custom configuration. Use the arrow keys to move to yes to get the common installation. This is all we need for now. It should ask for a password again. The most easy thing to do is to use the same password throughout the whole installation procedure. Type the password from before in and hit *enter*. It should ask you for another password. Do the same again.

The installation will now ask you for a root password. Type in the password we have been using the whole time and hit *enter*. It should now ask you a few questions. Type in the answers to those question and hit *enter* overtime.

The answers are as follows:
- Change root password = n
- Remove anonymous users = y
- Disalow remote root login = y
- Remove test database = y
- Reload privilege tables now = y

These settings should make the database a little more secure. 

Once the installation has finished, we have a few more things to do.