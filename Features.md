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
### Raspberry Pi connect
## Direct
# Starting and terminating the robot arm application code
# Utilising the Raspberry Pi as a general purpose computer
## Internet access
## Applications
### Installed
### How to install other applications

