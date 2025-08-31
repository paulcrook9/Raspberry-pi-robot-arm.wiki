Connect the power supply as shown in Figure 1.

<figure>
<img src="https://github.com/user-attachments/assets/91dc8232-7414-41a7-8291-2ff277478941" alt="Alt Text" width="500" height="500">
<figcaption>Figure 1</figcaption>
</figure>

<br>
<br>
<br>
<br>

Connect the game pad and USB to audio jack converter to the USB ports as shown in Figure 2.

<figure>
<img src="https://github.com/user-attachments/assets/e58d2220-8024-44b1-8794-d1fd99cb1d5d" alt="Alt Text" width="500" height="500">
<figcaption>Figure 2</figcaption>
</figure>

<br>
<br>
<br>
<br>

Attach either a set of headphones or a powered speaker to the audio jack.

In Figure 1 you will see 2 blue buttons. The button closest to the power connector enables power to the Raspberry Pi board. Depress this button first. The second button enables power to the motor control board. Depress this button after power has been supplied to the Raspberry Pi board.

Following power up of the system, it will be necessary for the user to access the Raspberry Pi via a secure shell from another computer. Once logged in, the user should enter the following command:

./start_robotarm.sh

Audio will be provided at the headset or speaker. Following a welcome message, the system performs calibration of the robot arm. The user is then given audio instructions outlining how the robot arm is controlled using the connected game pad. There are 6 directions of movement, up, down, right, left, forward and back. The jaws of the robot are can also be open and closed. The robot arm will cease movement in a particular direction once the limits of movement in that direction is reached.