# Lab 1 - Well-Equipped 1/17/19

# By: Cameron Magolan, Kayla Danicki, & Truc Nguyen

# Summary
The first lab's goal is to familiarize ourselves with the lab and demonstrate proper use of electronic testing equipment. We started out with four resistors and four capacitors. We were to determine the value of the resistors and capacitors based off of their codes and compare those values to the actual values we read using various multimeters. All values measured were within the tolerances. We then used the DC Power Supply to measure how closely the output voltages matched the set voltages. It appeared that voltage two was slightly higher than voltage one most of the time. However, the measured values were no more than 0.2 volts away from the desired set voltage. Lastly, we attached the function generator to the proto board and created a 2kHz sine wave. We used five different methods to find the amplitude and frequency of the wave. All of the methods were fairly even when finding the frequency of the waves, but the multimeters read a much lower value for the amplitudes than the other 3 methods. 

# Materials
1. Resistors 
 *  270k ohm +/- 5%
 *   82 ohm +/- 5%
 *   4.7M ohm +/- 5%
 *  1.2k ohm +/- 5%
2. Capacitors
*    103K
*    105Z
*    10uF 50V
*    100uF 50V
3. Wires
4. Alligator Clips

# Assembly Procedures
See Testing Procedures below. 

# Test Equipment
1. Fluke Digital Multimeter 
2. Generic Multimeter 
3. Dedicated Capacitance Meter
4. DC Power Supply
5. Function Generator
6. Oscilloscope
7. Proto board

# Test Procedures
* Objective 1 Procedures
1. Four random resistors were given, each with a different resistance value.
2. Based on the four colored bands on each resistor and the Resistor Color Code table (retrieved from http://nearbus.net/wiki/index.php?title=File:Resistor_color_codes), the value of each resistor was determined and recorded below. 
* Resistor: red purple yellow gold: 270k ohm +/- 5%
* Resistor: grey red black gold: 82 ohm +/- 5%
* Resistor: yellow purple green gold: 4.7M ohm +/- 5%
* Resistor: brown red red gold: 1.2k ohm +/- 5%
3. By using the Fluke Digital Multimeters (DMM) and the Generic DMM, the actual resistance value of each resistor was measured and recorded. To test the resistances of the resistors, alligator clamps on the Digital Multimeter were clamped to each side of the resistor while the Digital Multimeter was turned to resistance and the value was read off the screen. 
4. The two tables of expected resistance and actual resistance recorded were created, then used to compare and check whether the actual values fall within allowable values (which they were).
5. After completion of measuring the four resistors, four capacitors, which consisted of two ceramic capacitors and two electrolytic capacitors, were given.
6. Based on characters code written on each capacitor and the capacitors' values table (retrieved from http://music-electronics-forum.com/attachments/31376d1415574411-capacitorscheatsheet), the value of each capacitor was determined and recorded.
* Ceramic capacitor 1: 103K: 0.01 uF +/- 10%
* Ceramic capacitor 2: 105Z: 1 uF +80%, -20%
* Electrolytic capacitor 1: 10 uF 50V
* Electrolytic capacitor 2: 100 uF 50V
7. By using Fluke Digital DMM and Dedicated Capacitance Meter, actual capacitance value of each capacitor were measured and recorded. This measurement was conducted via alligator clamps as previously described but the DMM was set to capacitance. 
8. After collecting the measured values and expected values, these values were compared to see whether or not the capacitance was within the expected range.
9. Once the resistors and capacitors were measured, a D.C. Power Supply was retrieved and power was turned on. At the V1 and the V2 knob, the voltage of each was initially set to +1.5V. At this voltage, the Fluke DMM was used to measure and record the actual output voltage of each setting, respectively.
10. Repeat this procedure for +7.0V and +12.0V.
11. Then the measured voltages and expected values were compared.
12. After completing the V1 and V2 knob settings, turn the +5V output knob was set to +5.0 and a Fluke DMM was used to measure and record the actual output voltage. 
13. This value was then compared to the expected one.
14. From the instructions from the TA, a Function Generator (FG), Proto Board, Oscilloscope, and some electrolytic cable was used to reproduce a circuit diagram.  
15. Once the system is set up, the FG  was set to produce a 2 kHz sine wave and the oscilloscope was turned on to observe the wave.
16. The amplitude (voltage) and frequency (hertz) of the wave was then measured 5 different ways:
* "Counting squares" on the oscilloscope screen: Which is a method where each square was equally spaced and the number of squares each wave took were counted and then multiplied together to get the observed values. 
* Using the movable cursors on the oscilloscope: Which is a method that utilizes the oscilloscope itself to get the measured values via human input of two cursors. 
* Using the measurement features of the oscilloscope: Which is a method where the oscilloscope calculated the measured values without human input. 
* Generic DMM: Which is a method previously described and completed via a Generic digital multimeter.
* Fluke DMM: Which is the same as the Generic DMM but is completed via a Fluke digital multimeter. 
17. After the steps above were completed, objective 1 was met. 
*Objective 2 Procedures
1. To meet the objective of familiarizing ourselves with GitHub, a link was provided and a tutorial was completed. 
2. After completion of the tutorial, we verified that the repositories and the tutorial were complete. 
3. We then created a repository for this lab which was used to set up this Wiki and completed the lab report. 

# Test Results
![](https://raw.githubusercontent.com/clma259/BAE305-sp19-Lab1/master/BAE%20305%20lab%201%2C1.png)
![](https://raw.githubusercontent.com/clma259/BAE305-sp19-Lab1/master/BAE%20305%20lab%201%2C2.png)

# Discussion
Through the completion of this lab, there were no design decisions that impacted the results. This is because the decisions made were followed via the instructions provided. However, while completing the lab, various questions were asked. These questions include:
* Q1: Do the instruments agree with each other and with the expected value? (The Resistors and Capacitors)
* Q2: Do the instruments agree with each other? (DC Power Supply)
* Q3: Do the instruments agree? (The Function Generator and the methods used)

The answers to these questions are:
* Q1: Yes, all of the resistors' actual readings did agree with the expected value range. For the two ceramic capacitors, we could find the tolerances and with the tolerances, the instruments agree with each other. However, with the electrolytic capacitors, we could not find the tolerances. Therefore, we cannot determine if the instruments agree but if some assumptions about the tolerances were made, we could conclude that the instruments do agree. 
* Q2: Through the utilization of the DC Power Supply, the results conclude that the instruments agree. This is because the measured voltages were within tolerance of the expected voltages. 
* Q3: With the use of the five methods described in the Testing Procedures Section and the function generator setup, it can be determined that the instruments agree with each other. This is because all of the measured amplitudes(V) were within 1 Volt.     

Therefore, with completion of this lab, we completed objective 1 which was to use the lab equipment to measure and verify equipment, component, and circuit values. Additionally, we explored github to learn how to write and submit lab assignments.  


***
