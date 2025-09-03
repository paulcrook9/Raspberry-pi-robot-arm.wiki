# Hardware
The system consists of 2 boards:
* a Raspberry Pi 5 running Pi OS and booted from an installed SD card
* a motor control board, providing drivers for the stepper motors and servo of the robot arm

The power supply is connected to the motor control board and this in turn provides power to the Raspberry Pi.

A USB to audio jack converter is connected to one of the USB ports of the Raspberry Pi. A powered speaker or headset should be connected to this audio jack. Instructions are provided via this audio channel.

A gamepad is connected to another USB port of the Raspberry Pi. This is used to control the movement of the robot arm.

The robot arm itself has 3 axes of movement controlled by stepper motors and optical sensors. The gripper is controlled by a servo motor.

# Software
The application is written in Python. The complete code base and the associated virtual environment is included in this repository.

The top level module 'gamepadMoveClassAudio.py' is invoked from a Bash script 'start_robotarm.sh' which needs to be run by the user when the system is activated. The application will continue to execute until terminated via Control-C keystroke.

# Access
The system can be accessed in 2 ways:
* Headless - no keyboard, monitor or mouse connected to the Raspberry Pi
* Direct - keyboard, monitor and mouse connected to the Raspberry Pi

It will initially be necessary to operate the board in Direct mode so the wifi network can be configured.
## Headless
To remotely control your Raspberry Pi from another device on your local network, use one of the following services:
* Secure shell (SSH)
* Virtual network connection (VNC)
* Raspberry Pi connect
### Secure shell
Open a terminal window on your computer and enter the following command, replacing the <ip address> placeholder with the IP address of the Raspberry Pi you’re trying to connect to and <username> with your username:

_ssh username@ip address_

When the connection works, you will see a security warning. Type yes to continue. You will only see this warning the first time you connect.

Enter your account password when prompted.

You should now see the Raspberry Pi command prompt:

_username@ip address ~$_

You are now connected to the Raspberry Pi remotely, and can execute commands.
### Virtual network connection
Sometimes it is not convenient to physically work with a device. Virtual Network Computing (VNC) allows you to control the desktop of one device from another.

VNC relies upon a client and a server. The client runs on a device you can physically interact with, such as a personal laptop, desktop, tablet, or phone. The server runs on your Raspberry Pi. When you use VNC, the client transmits keyboard and mouse events to the server. The server executes those events on your Raspberry Pi, and returns screen updates to the client.

The VNC client displays the desktop of your Raspberry Pi in a window. You can interact with the desktop as though you were working on the Raspberry Pi itself.

Raspberry Pi OS includes [wayvnc](https://github.com/any1/wayvnc). This provides a VNC server that has been enabled on the Raspberry Pi.

To connect to the Raspberry Pi, you’ll need the following:
*  a device running the VNC client, connected to the same network. A suitable VNC client is [RealVNC](https://www.realvnc.com/en/connect/download/viewer/?lai_vid=nXvELWp3NimB5&lai_sr=0-4&lai_sl=l&lai_na=541511)
* the hostname or IP address of the Raspberry Pi
* the username and password

### Raspberry Pi connect
You can access the Raspberry Pi remotely from a browser on another device using Raspberry Pi Connect. Connect handles configuration automatically, so you don’t have to find your Raspberry Pi’s local IP address, your network’s public IP address, or modify your local network firewall to enable external access.

Connect includes the ability to screen share.

For more information, see [the Connect documentation](https://www.raspberrypi.com/documentation/services/connect.html).


## Direct

It is possible to directly access the Raspberry Pi. In order to do this you will need:
* a monitor connected to the HDMI port of the Raspberry Pi
* a mouse connected to a USB port of the Raspberry Pi
* a keyboard connected to a USB port of the Raspberry Pi
* the username and password

# Starting and terminating the robot arm application code

Access the Raspberry Pi either remotely or directly utilising one of the methods detailed above. From a terminal window enter the following command: './start_robotarm.sh'

Audio instructions will then be provided to the user and, following this, the user will be able to control movement of the robot arm using the gamepad.

To terminate the application type CNTRL-C in the terminal window.

# Utilising the Raspberry Pi as a general purpose computer
The Raspberry Pi can be utilised as a general purpose network connected computer. This can be accomplished either by desktop sharing via VNC or Pi Connect. Alternatively, you can directly connect a monitor, keyboard and mouse, as detailed above. It should be noted however, that if you are using resource intensive applications such as the Chromium browser, the remote desktop methods can be a little slow and direct access is probably preferred.

## Internet access
To enable network access, it is necessary to either directly connect an Ethernet cable from your local router to the Raspberry Pi or configure the local wifi credentials. Prior to establishing a network connection it will not be possible to access the board via any of the remote access methods detailed above, (ssh, VNC or Pi Connect).
The Raspberry Pi has a firewall enabled with certain ports left open to facilitate remote access with a static IP address.

## Applications
Beyond the robot arm application, a number of general purpose applications have been installed on the Raspberry Pi and can be accessed from the start menu at the top right of the desktop. These applications include:
* Visual Studio Code (IDE)
* Chromium web browser
* VLC media player

If you wish to install further applications, click on the 'Pi-Apps' icon on the desktop. This will provide a categorised list of available applications.

