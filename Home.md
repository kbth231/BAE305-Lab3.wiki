# Laboratory Report for Lab 3 of BAE305 Spring 2024
# Lab 3 – Let's Switch: Transistors as Switches
By: Kynady Thomas and Natalie Cupples

February 17, 2025

# Summary
The goal of this lab is to learn how to use different pieces of electronic testing equipment for future labs. To do this, we practiced generating and measuring resistance, voltage and capacitance using a Digital Multimeter, an oscilloscope, a Function Generator, and a Direct Current Power Supply. Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki. At the end of this lab, we successfully operated different electronics and recorded data for various components.

# Materials DONE
*  A Digital Multimeter
* A DC Power Supply
* An LED 
* A Sliding Switch
* An electric motor 
* A NTE 125 diode
* A 1 kΩ trimmer potentiometer
* A TIP31C transistor

# Assembly Procedures
**Part 1-LED Driving Circuits**
1. Measure the values of the resistors being used in your circuits. Record in a table (Table 1).
2. Build the circuit shown in Figure 3. Measure the voltages at each test point. Record the results in a table (Table 2). Use the measured voltages and resistances to calculate the currents through R1 using Ohm's Law.  
   a. Do not use the voltage drop across the LED in Ohm's Law. Use the measured voltage and the measured resistance.
   b. Measure the voltages at each point with respect to ground (T4). Attach the black multimeter probe at a point closest to the switch terminal to ensure that you do not include any small voltage drops.
   c. T1 should be 5V, but will deviate slightly due to small voltage drops. Make sure to measure as close to the resistor terminal as possible and record the value for use in calculations.
3. Build the circuit shown in Figure 4 and measure the voltages at each test point. Connect point T7 to the 5VDC output and T1 to the main output. Record results in a table (Table 3). Use the voltage values to calculate the currents through the various resistors.
   a. Do not use the voltage drop across the LED or the transistor in Ohm's Law. You must use a component with a known resistance to calculate current.
   b. Measure the voltages at each test point with respect to ground (T4).
   c. T1 and T7 should be 5V but will likely deviate slightly due to small voltage drops.


# Test Equipment
1. Digital Multimeter
2. Oscilloscope
3. Function Generator
4. DC Power Supply

# Test Procedures
* Determine the color code, expected resistance and tolerance, and maximum and minimum values. In addition, measure the resistance of the resistor using the DMM. Summarize the results in a table. 
* Measure the capacitance of each capacitor by first estimating the value and then measuring the actual value using the DMM.
* Plug in the D.C. Power Supply and turn it on. Identify the settings, knobs, and display values. Set the main output current to 0.25 A and set the voltage to +1.5V, then +7V, and then +12V. Measure each voltage using the DMM. 
* Repeat previous step in the 3.3/5V and 12V outputs.
* Connect a 10k resistor to the output of the Function Generator to produce a 2kHz sine wave of maximum amplitude and observe the signal using the oscilloscope. Measure the amplitude and frequency of the wave the following ways:
1. "Counting Squares" on the oscilloscope screen.
2. Using the moveable cursors on the oscilloscope.
3. Using the measurement features of the oscilloscope.
4. Using the DMM.

# Test Results
The results obtained for step 1 of this lab are shown in the table below.

**Table 1-Resistor Values Table**
|Color Code|Expected Value (&Omega;)|Maximum Value (&Omega;)|Minimum Value (&Omega;)|Measured Value (&Omega;)|
|----------|----------|----------|----------|----------|
|Red-Red-Gold-Gold|2.2+/-5%|2.31|2.09|2.2|
|Brown-Black-Brown-Gold|100+/-5%|105|95|99|
|Red-Red-Orange-Gold|3.3k+/-5%|3.465k|3.135k|3.3k|
|Red-Red-Green-Gold|2.2x10^6+/-5%|2.31x10^6|2.09x10^6|2.22x10^6|
   
2. The results obtained for step 2 of this lab are shown in the table below.

**Table 2-Capacitor Values Table**
|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|100|x|No|
|0.001|0.0041|Yes|
|2.2x10^-5|4.1x10^-4|No|
|1|1.25|Yes|

3. The results obtained for step 3 of this lab are shown in the table below.

**Table 3-Voltages Connected to Power Supply**
|Expected Value (V)|Measured Value (V)|3.3/5V Output (V)|12V Output (V)|
|----------|----------|----------|----------|
|+1.5|1.503|5.18|11.99|
|+7|7.0|5.18|11.99|
|+12|12.0|5.18|11.99|

4. The results obtained for step 4 of this lab are shown in the table below.

**Table 4-Voltages Connected to Power Supply**
|Method of Measurement|Measured Amplitude (V)|Measured Frequency (kHz)|
|----------|----------|----------|
|Counting Squares|6.25|2.1|
|Moveable Cursors|6.56|2.27|
|Measurement Features|6.5|2.26|
|Fluke DMM|4.38|2.26|

# Discussion
We were able to determine that all resistors fell within the tolerance as shown in Table 1. We initially found that Resistor 1 did not fall within the tolerance due to the resistance in the cables of the DMM. However, after finding the resistance in the cables by connecting the leads of the DMM, we found that Resistor 1 fell within the tolerance. We also found that the electrolytic capacitor was unable to be measured using the DMM. We estimated it to be 1*10^-4 F, however, the DMM displayed an "Out of Range" message. We were able to determine that the meter on the D.C. Power Supply was approximately the same value that was measured by the DMM as shown in Table 3. However, we attributed this almost negligible difference to resistances in the cables of the DMM. The function generator was set to produce a 2kHz sine wave and was observed via oscilloscope. The amplitude and frequency of the sine wave were measure 4 ways, as outlined in Test Procedures. We found that the frequency measurement was relatively consistent (approximately 2.2 kHz). Methods 1-3 of measuring the amplitude of the sine wave were similar, but method 4 resulted in a slightly different value. The DMM uses RMS or root mean square to calculate amplitude. This means that the measured amplitude was divided by the square root of two, which resulted in a slightly lower value of 4.38V.

# Conclusion
In summary, all of the resistors fell in tolerance after taking into account the resistance in the cables of the DMM. Two of the four capacitors were measured to be what they were estimated to be. Capacitor 1 displayed an "out of range" message on the DMM when the measurement was taken. We discovered that the D.C. Power Supply supplies approximately the voltage and current that it is set to. We used four methods to determine the amplitude and frequency and found that the four methods produced similar measurements. Three of the four methods used to measure amplitude produced similar measurements with the other producing a smaller amplitude due to RMS. We found that using the measurement features on the oscilloscope was the most efficient way to measure amplitude and frequency.
