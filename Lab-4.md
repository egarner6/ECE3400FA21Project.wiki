# Welcome to my ECE 3400 Lab 4!

### _The final lab for this course!_

> The motivation for this lab was to combine all parts of labs 1 through 3 to have a robot drive through an unknown maze and detect two LED "treasures" frequencies to report back to a base station with a four digit seven segment display.


### On our robot, we had the following hardware:
* 2 servos
* 3 ultrasonics sensors
* 3 Phototransistors
* 1 microphone
* 1 RF transmitter

![](https://github.com/egarner6/ECE3400FA21Project/blob/main/IMG_2765.png)


### On our robot, we had the following software:
* Motion (PID, DFS)
* Phototransistor to RF to seven segment display

For the motion in this lab, we planned to implement PID (proportional integral derivative controller) and Depth-First Search. We ended up implementing PID but not DFS due to time.  PID is a control algorithm that takes input from the Ultrasonic sensors and is constantly changing each of the servo's speeds to maintain proper placement between walls while driving down a hallway. Developing PID was crucial for the success of our maze running robot as one turn at the beginning being 1 degree off would result in confounding error. Eventually, the robot would hit walls left and right and would have no way to fix it. After a ton of fantastic debugging by my partner, our robot was able to correct driving errors through PID. We moved away from DFS by the end of the lab because we did not have enough time after working on other parts of our robot. Instead, we worked on perfecting our turning and PID.

Another design choice we made due to time was not coding FFT and instead using the override button. While planning our project, we put FFT low on the priority list. We decided that if our robot couldn't drive or detect treasures, it wouldn't matter if FFT worked. However, if FFT didn't work, we could still work on driving and detecting treasures.

During the final demo, our robot had trouble when/if it got stuck in a corner. Overall, I was proud of our robot and its driving skills. As well, I was proud of its ability to report the frequency of the LEDs accurately to the base station and display correct values. If we had more time to improve our robot, I would work more on its ability to move around open areas. There were many close turns where there was only one wall available at a time. Our robot was coded to use one wall for PID if two walls were not available, which helped in these situations. As well, I would like to improve our robot's navigation. In the end, we used right wall following for our robot due to time. If we could, I would like to further investigate depth-first search.