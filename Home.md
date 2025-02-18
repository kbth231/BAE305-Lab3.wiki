# Laboratory Report for Lab 3 of BAE305 Spring 2024
# Lab 3 – Let's Switch: Transistors as Switches
By: Kynady Thomas and Natalie Cupples

February 17, 2025

# Summary DONE
The goal of this lab is to learn about/how to use diodes and transistors. To do this, we practiced controlling the current that ran through LEDs and motors using a bipolar junction transistor (BJT) and a switch. We also worked with instruments and equipments such as multimeters, power supplies, resistors, and potentiometers to create detailed circuits. At the end of this lab, we successfully operated different electronics and recorded data for various components.

# Materials DONE
* A Digital Multimeter
* A DC Power Supply
* An LED 
* A Sliding Switch
* An electric motor 
* A NTE 125 diode
* A 1 kΩ trimmer potentiometer
* A TIP31C transistor

# Assembly Procedures DONE
**Part 1-LED Driving Circuits**
1. Measure the values of the resistors being used in your circuits. Record in a table (Table 1).
2. Build the circuit shown in Figure 3. Measure the voltages at each test point. Record the results in a table (Table 2). Use the measured voltages and resistances to calculate the currents through R1 using Ohm's Law. 

![image](https://github.com/user-attachments/assets/bf590254-61f2-424a-8f7a-f81481fbcf5e)

   a. Do not use the voltage drop across the LED in Ohm's Law. Use the measured voltage and the measured resistance.

   b. Measure the voltages at each point with respect to ground (T4). Attach the black multimeter probe at a point closest to the switch terminal to ensure that you do not include any small voltage drops.

   c. T1 should be 5V, but will deviate slightly due to small voltage drops. Make sure to measure as close to the resistor terminal as possible and record the value for use in calculations.

3. Build the circuit shown in Figure 4 and measure the voltages at each test point. Connect point T7 to the 5VDC output and T1 to the main output. Record results in a table (Table 3). Use the voltage values to calculate the currents through the various resistors.

![image](https://github.com/user-attachments/assets/2f0cab33-a952-465e-be3d-63f2d5c8ed61)

   a. Do not use the voltage drop across the LED or the transistor in Ohm's Law. You must use a component with a known resistance to calculate current.

   b. Measure the voltages at each test point with respect to ground (T4).

   c. T1 and T7 should be 5V but will likely deviate slightly due to small voltage drops.

4. Build the circuit shown in Figure 5 and measure the voltages at each test point. Record the values in Table 4. Use the measured voltage values to calculate the currents through various components.

![image](https://github.com/user-attachments/assets/957b94cc-4eed-4e3c-b55f-d73004acf1ae)

   a. Take the **_Dim LED_** measurements at the lowest voltage level (T6) from the 1k Potentiometer (R3), where the LED is just barely visible. Take the **_Bright LED_** measurements at the lowest voltage level, where the LED just reached its full brightness.

   b. Connect a multimeter to AT2. Determine whether the voltage at T2 is changing. If the voltage is not changing, the brightness is not changing. (Use this to identify the minimum and maximum brightness points).

   c. Use the potentiometer to change the voltage at T6. Choose two values between the voltages recorded for the **_Bright LED_** and _**Dim LED**_ levels to record the measurements in Table 4. 

Part 2-Motor Driving Circuit
5. Build the circuit shown in Figure 6 and measure the voltages at each test point. Record results in Table 5. Use the measured voltages to calculate the currents through various components.

   a. Take the **_Slow Motor_** measurements at the lowest voltage level (T6) from the 1k potentiometer (R3), which is the voltage at which the motor is just barely starting to move. Take the **_Fast Motor_** measurements at the lowest voltage, which is the lowest voltage level at which the motor appears to be at full speed.

   b. Connect a multimeter to T2. If the voltage at T2 is not changing, the speed is not changing because the motor's speed is related to the current. This will help you identify the minimum and maximum speed points.

   c. Use the potentiometer to change the voltage at T6. Choose two different values between the **_Slow Motor_** and **_Fast Motor_** levels. 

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

# Test Results DONE
The results obtained for step 1 of this lab are shown in the table below.

**Table 1-Resistor Values Table**
|Expected Value (&Omega;)|Measured Value (&Omega;)|
|----------|----------|
|270|269.7|
|1,000|984|
|2.2|2.3|
   
2. The results obtained for step 2 of this lab are shown in the table below.

**Table 2-Measurements when LED Circuit is Connected to Switch**
|Test Point|Voltage (Switch On) (V)|Voltage (Switch Off) (V)|
|----------|----------|----------|
|T2|1.936|5|
|T3|0.041|3.66|
|T1|5|5|
|**Component**|**Voltage Across (Switch On) (V)**|**Voltage Across (Switch Off) (V)**|
|R1|3.08|0|
|LED1|1.924|0.034|
|S1|0.015|0|
|**Component**|**Current Through (Switch On) (mA)**|**Current Through (Switch Off) (mA)**|
|LED1|11.27|0|

3. The results obtained for step 3 of this lab are shown in the table below.

**Table 3-Measurements when LED Circuit is Connected Through Transistor**
|Test Point|Voltage (Switch On) (V)|Voltage (Switch Off) (V)|
|----------|----------|----------|
|T2|2.23|5|
|T3 (VCE)|0.12|3.67|
|T5 (VBE)|0.698|0|
|T6|5|0|
|**Component**|**Voltage Across (Switch On) (V)**|**Voltage Across (Switch Off) (V)**|
|R1|2.973|0|
|LED1|1.911|0.038|
|R2|4.296|0|
|S1|4.52|0|
|**Component**|**Current Through (Switch On) (mA)**|**Current Through (Switch Off) (mA)**|
|LED1 (IC)|11.23|0.01|
|R2 (IB)|4.38|0.01|

4. The results obtained for step 4 of this lab are shown in the table below.

**Table 4-Measurements when Controlling LED Circuit with Transistor**
|Test Point|Voltage (Dim LED) (V)|Voltage (Midpoint 1) (V)|Voltage (Midpoint 2) (V)|Voltage (Bright LED) (V)|
|----------|----------|----------|----------|----------|
|T2|4.773|1.974|2.005|2.185|
|T3 (VCE)|3.1|0.046|0.176|0.19|
|T5 (VBE)|0|0.66|0.683|0.7|
|T6|0.55|1.879|3.405|5|
|**Component**|**Voltage Across (Dim LED) (V)**|**Voltage Across (Midpoint 1) (V)**|**Voltage Across (Midpoint 2) (V)**|**Voltage Across (Bright LED) (V)**|
|R1|0.106|1.672|2.87|3|
|LED1|1.637|1.84|1.91|1.917|
|R2|0.005|0.056|0.545|2.297|
|**Component**|**Current Through (Dim LED) (mA)**|**Current Through (Midpoint 1) (mA)**|**Current Through (Midpoint 2) (mA)**|**Current Through (Bright LED) (mA)**|
|LED1 (IC)|0.79|5.26|6.25|10.4|
|R2 (IB)|0.13|2.13|3.8|4.33|
|Gain (IC/IB)|6.08|2.47|1.645|2.402|

5. The results obtained for step 5 of this lab are shown in the table below.

**Table 5-Measurements when Controlling Motor with Transistor**
|Test Point|Voltage (Slow Motor) (V)|Voltage (Midpoint 1) (V)|Voltage (Midpoint 2) (V)|Voltage (Fast Motor) (V)|
|----------|----------|----------|----------|----------|
|T2|4.86|4.82|4.78|4.76|
|T3 (VCE)|3.83|2.54|1.75|0.274|
|T5 (VBE)|0.662|0.666|0.713|0.724|
|T6|1.086|1.93|3.93|4.97|
|**Component**|**Voltage Across (Slow Motor) (V)**|**Voltage Across (Midpoint 1) (V)**|**Voltage Across (Midpoint 2) (V)**|**Voltage Across (Fast Motor) (V)**|
|R1|0.109|0.175|0.175|0.18|
|M1|1.43|4.35|4.4|4.5|
|R2|0.36|1.59|2.43|3.24|
|**Component**|**Current Through (Slow Motor) (mA)**|**Current Through (Midpoint 1) (mA)**|**Current Through (Midpoint 2) (mA)**|**Current Through (Fast Motor) (mA)**|
|LED1 (IC)|63.9|76.9|79.2|83.6|
|R2 (IB)|0.32|1.84|3.2|4.35|
|Gain (IC/IB)|199.69|41.52|24.75|19.22|

# Discussion
We were able to determine that all resistors fell within the tolerance as shown in Table 1. We initially found that Resistor 1 did not fall within the tolerance due to the resistance in the cables of the DMM. However, after finding the resistance in the cables by connecting the leads of the DMM, we found that Resistor 1 fell within the tolerance. We also found that the electrolytic capacitor was unable to be measured using the DMM. We estimated it to be 1*10^-4 F, however, the DMM displayed an "Out of Range" message. We were able to determine that the meter on the D.C. Power Supply was approximately the same value that was measured by the DMM as shown in Table 3. However, we attributed this almost negligible difference to resistances in the cables of the DMM. The function generator was set to produce a 2kHz sine wave and was observed via oscilloscope. The amplitude and frequency of the sine wave were measure 4 ways, as outlined in Test Procedures. We found that the frequency measurement was relatively consistent (approximately 2.2 kHz). Methods 1-3 of measuring the amplitude of the sine wave were similar, but method 4 resulted in a slightly different value. The DMM uses RMS or root mean square to calculate amplitude. This means that the measured amplitude was divided by the square root of two, which resulted in a slightly lower value of 4.38V.

# Conclusion
In summary, all of the resistors fell in tolerance after taking into account the resistance in the cables of the DMM. Two of the four capacitors were measured to be what they were estimated to be. Capacitor 1 displayed an "out of range" message on the DMM when the measurement was taken. We discovered that the D.C. Power Supply supplies approximately the voltage and current that it is set to. We used four methods to determine the amplitude and frequency and found that the four methods produced similar measurements. Three of the four methods used to measure amplitude produced similar measurements with the other producing a smaller amplitude due to RMS. We found that using the measurement features on the oscilloscope was the most efficient way to measure amplitude and frequency.
