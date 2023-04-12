Welcome to the -Design-of-a-General-Purpose-8-Bit-Timer-with-Simplified-Counter-Module-for-a-System-On-Chip-in-Veri wiki!
MOTIVATION
To build a timer module which can keep track of the process and determine the duration of that process, which can further be used for other applications. In addition to this the aim of the project was to develop a timer module which up counts every second thus provides ease of comparison when a time limit is given by the user. The input clock of higher frequency is reduced to a lower such that the input to the comparator is in terms of seconds for real time comparison to user given input. Finally a trigger is generated when the value is matched. The main purpose of this project is to generate trigger upon reaching the value that is given at input and keep track of time taken to complete any task or process[

Objectives 
The objectives of the project are 
1. To design a timer that operates in two modes. 
a) In the first mode the timer enables an interrupt when the time equals the amount of the loaded by the user. 
b) In the second mode it works as time recorder, which records the time the devices are on. 
2. Simulate the designed module to test the functionality using Xilinx tool. 3. Test the prototype working on FPGA ARTY A7 board. 

