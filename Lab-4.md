## Welcome to my ECE 3400 Lab 4!

### _The final lab for this course!_

> The motivation for this lab was to combine all parts of labs 1 through 3 to have a robot drive through an unknown maze and detect two LED "treasures" frequencies to report back to a base station with a four digit seven segment display.


***


### On our robot, we had the following hardware:
* 2 servos
* 3 ultrasonics sensors
* 3 Phototransistors
* 1 microphone
* 1 RF transmitter

### On our robot, we had the following software:
* Motion (PID, DFS)
* Phototransistor to RF to seven segment display

For the motion in this lab, we planned to implement PID (proportional integral derivative controller) and Depth-First Search. We ended up implementing PID but not DFS due to time.  PID is a control algorithm that takes input from the Ultrasonic sensors and is constantly changing each of the servo's speeds to maintain proper placement between walls while driving down a hallway. Developing PID was crucial for the success of our maze running robot as one turn at the beginning being 1 degree off would result in confounding error. Eventually, the robot would hit walls left and right and would have no way to fix it. After a ton of fantastic debugging by my partner, our robot was able to correct driving errors through PID. We moved away from DFS by the end of the lab because we did not have enough time after working on other parts of our robot. Instead, we worked on perfecting our turning and PID.