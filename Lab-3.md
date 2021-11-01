## Welcome to my ECE 3400 Lab 3!

For this lab, we simulated circuits in LTspice, used Arduino to read data from a microphone, and coded in MATLAB to find an Hhat function for a variety of frequencies. An Hhat function is the ratio between the output signal's spectrum and the input signal's spectrum. Our circuit for this lab included a microphone, capacitors, resistors, and a filter built from capacitors and resisters. This allowed us to look at filtered and unfiltered data. Additionally, we learned about FFT in Arduino, which is Fourier analysis with the help of an Arduino library.

Below is the low-pass filter schematic in LTspice. A low-pass filter lets signals pass under a certain threshold.
[[https://github.com/egarner6/ECE3400FA21Project/blob/main/Screenshot 2021-11-01 161833.jpg]]

A high-pass filter lets signals pass above a certain threshold. The difference between the schematic for a high-pass and low-pass filter is that the resistor and capacitor are in different places. For both, to measure the output voltage, the schematic is probed in the top right corner, between the resistor and capacitor.

For the next part of the lab, we breadboarded a microphone into our robot. This required a good amount of debugging as we missed connecting our grounds. Thankfully, we did resolve this and were able to receive data from the microphone.
[[https://github.com/egarner6/ECE3400FA21Project/blob/main/IMG_2051.jpg]]

Next, we programmed in Arduino to take in the data. As well, we worked in MATLAB to take in this data. Below is input from our microphone for a tone played at 500Hz unfiltered. Afterward, we added an amplifier to our circuit to clean up our spectrum of our frequency signal at 500Hz.

Additionally, we worked on processing our microphones data to compare the signal that the simulated circuit produced and our circuit in lab.
[[https://github.com/egarner6/ECE3400FA21Project/blob/main/Screenshot 2021-11-01 165407.jpg]]

Finally, we looked at and compared signals processed by Fourier Analysis at three different frequencies: 500Hz, 700Hz, and 900Hz.
[[https://github.com/egarner6/ECE3400FA21Project/blob/main/Screenshot 2021-11-01 165539.jpg]]
[[https://github.com/egarner6/ECE3400FA21Project/blob/main/Screenshot 2021-11-01 165555.jpg]]
[[https://github.com/egarner6/ECE3400FA21Project/blob/main/Screenshot 2021-11-01 165614.jpg]]

Overall, I feel that I learned quite a bit about signals, processing, and furthered my understanding of breadboarding circuitry.