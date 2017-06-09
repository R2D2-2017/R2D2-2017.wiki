The following sections explain how to attach a 7" raspberry pi toch screen to your raspberry pi. They also inform on some of the specifications of the display and how to power the display. Lastly it shows you some usefull settings for the touch screen. 

## Hardware specifications

- RGB 800×480 display @60fps
- 24-bit colour
- FT5406 10 point capacitive touchscreen
- 70 degree viewing angle
- 7" in diameter

## Installation (Hardware)

The first thing to do after taking the raspberry pi out of the box is to attach the thin white cable to the screen. Doing this later on will make it slightly more difficult. The cable has to be pushed into a brown socket by pulling out the black part first, then push the cable in and push the black part back down again. Do not try to fully remove the black part. It only comes up a bit. [This](https://www.raspberrypi.org/wp-content/uploads/2015/08/ribbon.jpg) image shows you the brown socket and white cable.

Next we are going to attach the pi to the back of the screen. The screen comes with some metal stands that the pi can be attached to using some screws that are also included. When you do this make sure you attach the pi with the orientation seen in this image. [raspberry pi orientation](https://www.raspberrypi.org/wp-content/uploads/2015/08/rear_view.jpg). After this the white cable can be pushed into the socket just like we did in the first step. The socket it has to be put into can also be seen in the first picture where the white cable is already in the socket.

The last thing to do is to get power from the raspberry pi over to the screen. There are several options for this, but the most easy one is to use the red and black cables that came with the screen. If you attached the raspberry pi correctly, there should be some pins underneath the IO pins on the pi itself. These pins should be on the pcb of the screen. When you hold the screen with the white cable on the right and the ethernet port on the left, the 5 V should be the pin on the right side and the ground should be on the left. Attach the red wire to the 5 volt pin(right) and the black wire to the gnd(left). The last thing to do is to attach these 2 wires to 5v and ground. [This](https://pinout.xyz/) link shows where the 5V and ground are located on the pi. The red wire should again be attached to 5V on the pi and black wire to ground. Once finished it should look like [this](https://www.raspberrypi.org/wp-content/uploads/2015/08/GPIO_power.jpg) There are more options for powering the screen but this is the most easy one due to the parts for it already beeing included with the screen. The other options can be found in the link located in the sources section. If the method above is done the power input to the raspberry pi should be no less then 2A. 

## Display settings (software)

The display should be automatically detected and used when is has been attached correctly. If it dus not you might have to open a terminal window and type the following commands.

    sudo apt-get update
    sudo apt-get upgrade
    sudo reboot

Now the pi should automatically use the display. Touch should also work without a problem. If you need the raspberry pi to use hdmi if it is attached instead of the display, you will have to add `display_default_lcd=0` to the end of the /boot/config.txt file. This file should be opened from a terminal window with the `sudo nano /boot/config.txt` command.

If you need a virtual keyboard on the touch screen interface you can install this by typing `sudo apt-get install matchbox-keyboard`. After this the keyboard should be located in `main menu >> Accessoires >> Keyboard` where the main menu is on the top left (on raspbian). If it is not there you might have to enable it in the main menu by going to `main menu >> Preferences >> Main Menu Editor`. Here go to `Accessoires` on the left and then in the middle section make sure that Keyboard is on.

## Sources
- [Raspberry pi display](https://www.raspberrypi.org/blog/the-eagerly-awaited-raspberry-pi-display/)