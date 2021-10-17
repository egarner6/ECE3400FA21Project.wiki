## Welcome to my ECE 3400 Lab 2!

For this lab, my partner and I worked with infrared detection to enhance our robot. Infrared light has a longer wavelength than visible light and is therefore invisible to the human eye. This was important for future labs because the robot will need to navigate a maze with treasures around the maze with varied frequencies that it must detect.

The robot will be equipped with three phototransistors which are small sensors that increase their measured voltage as the amount of light hitting it increases. From there, the Arduino can relay information and the amount of light can be measured.

During the lab, we tested the phototransistor circuit which consisted of a signal generator, a resistor, and a blinking phototransistor on a breadboard. We attached an oscilloscope to evaluate the output waveform. Next, we connected a phototransistor to the Arduino and ran given code to measure the frequency of the light.

_Below is a picture of our oscilloscope's trace measurement of a 1kHz signal measured from our phototransistor:_
![](https://github.com/egarner6/ECE3400FA21Project/blob/main/JPEG%20image%206.jpeg)


_Our Serial Monitor display is as below, measuring the frequency when the Signal Generator was set to 1kHz:_
![](https://github.com/egarner6/ECE3400FA21Project/blob/main/JPEG%20image%20Serial%20Monitor.jpeg)

For the second part of the lab, we breadboarded a seven-segment display and started to make the base station for our robot. The goal of this part of this lab was to display 2468 on the four digit seven-segment display. Breadboarding was tedious as we utilized a seven segment display, a shift register, transistors, resistors, and the Arduino Nano Every.

_Here are a few more images from this lab:_
![](https://github.com/egarner6/ECE3400FA21Project/blob/main/JPEG%20image.jpeg)
![](https://github.com/egarner6/ECE3400FA21Project/blob/main/JPEG%20image%205.jpeg)