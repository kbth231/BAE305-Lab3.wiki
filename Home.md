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

# Test Equipment DONE
1. Digital Multimeter
2. DC Power Supply


# Test Procedures DONE
Part 1: LED Driving Circuits
* Test all resistors to verify that they are in the expected range of values. Record the results in Table 1. 
* Build the circuit shown below and measure the voltages at T1, T2, and T3 with the switch on and off. Also, measure the voltage across components R1, LED1, and S1 in addition to the current through LED1. Record all the results in Table 2. NOTE: Measure the voltages with respect to ground (T4) and remember that T1 should be close or equal to 5V (may be slightly different due to small voltage drops).
![](https://media-hosting.imagekit.io//fb0585c0977d4584/Picture1.jpg?Expires=1834448076&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=zm5gMk2QdNjdBzPT~6~Ln5w2JymqSFAWYRAecTGWegJ~eLOzQstrPE1o9e5XZeKfbx1ndT~G~OA7vAbPSO39-vmh7yqQ5WhVqbjcHKvfZRFThi-4xAgqtbd88LJJoxSRxmFJW6p1xorsib7plYhTCJ3Kcmri4gnB~2UTGeaNbFRb08QGhsTiRKn9w6gO2IxccocBSP7FiWMDkpRkP8y6haX3k5nkjpJQj3pCISauN~Y-JF7-p42Y~y7B-z5MWbsmWN47Rsp3NnTtYGfdkRF7LG8CQr5di~cCs2G6Ozx8VI0eecgN04tGsq1P7cfBX-0-WK7DFdjWM3yQJFVNETvMrg__)
* Build the circuit shown below and measure the voltages at T2, T3, T5, and T6 with the switch on and off. Also, measure the voltage across components R1, LED1, R2, and S1 in addition to the current through LED1 and R2. Record all the results in Table 3. NOTE: Measure the voltages with respect to ground (T4).
![](https://media-hosting.imagekit.io//bb712eb3c6a64ebe/Picture1fig1.jpg?Expires=1834451937&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=Jqa8PRM9Y7dWbO95YTvYSRKI5PCP44JnUEG4QrVzCcz4ifZBpBy9g~e8xKG3RJz1us5yxd-7nx~oOe-PSJc4k5D8qR19~n1-VCvkoKu8Qi8NKaGkAnfp~gCsMUvzqSZnNgIQAFM0O6yqwuX6L3UFbvJl6wRAJGFaq1l5z-XZ9cS7qoIs9aqEw7m-9ANSFdDtEmUeLgYxIEV~x4toWQlPuaN~uQG5h555Gs4H9jlcG~hUWkDzuq~yoYItH~9BiuPNcKl3lWPjalOTeWiT5M2zDRhB7IE9Knub~Yir2fdKPS3kqxNQt8iSvgrE7ZmXgHkPosVK4948LWghwUfwW2scjg__) 
* Build the circuit shown below and practice using the potentiometer to change the brightness of the LED. Using this component, measure the voltages at T2, T3, T5, and T6 at a dim level, bright level, and two midpoint levels. Also, measure the voltage across components R1, LED1, and R2 in addition to the current through LED1 and R2 at the four different points. Record all the results in Table 4 then calculate the gain using IC/IB. NOTE: If you attach a multimeter to T2 and the voltage is not changing, the brightness is not changing. 
![](https://media-hosting.imagekit.io//b5da44e2dc544336/fig3.jpg?Expires=1834452432&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=VE1JJ6K8rk89NZY9PPfktofI0VwLVhxEeXvTt2YmMWxeY5-6Kd5JcgUqLoIFDSi-xVZEqLl1liRmnEg155gLxzFRseuj-5eUEq0Lt~4jHdyeZrVXKli81Yo-0rCx4aSRVlXpRudrMtOscpogyEwSzMbBd6qiZHmJlGsWbiMCo7ls0y~417awyXDHUFANe42820YwflRgLCvMwBzLVuLS4MgAFAo8rUeQeaxg7vTJ4beHOO4wg~QysaEfYKF5cKk1y05wb2uDs3XnSLyyzIc-wFYLHDm1PBA8rF0gOLoktvl~qrqUlMSx3y-YJ8zaqQqHhM8kKuPwJOvTiRb4gzWjng__)
* Build the circuit shown below and practice using the potentiometer to change the speed of the attached motor. Using this component, measure the voltages at T2, T3, T5, and T6 at a slow level, fast level, and two midpoint levels. Also, measure the voltage across components R1, M1, and R2 in addition to the current through M1 and R2 at the four different points. Record all the results in Table 5 then calculate the gain using IC/IB. NOTE: If you attach a multimeter to T2 and the voltage is not changing, the speed is not changing. 
![](https://media-hosting.imagekit.io//0a1df1588a2c427a/fig5.jpg?Expires=1834452713&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=2YWNmYNaFDc4RjgajxeJOkaKW4yFh8wZ1F0jIDQPlrYX5qlvEsjCVgWdJAtWui3Z4MJbGKhGiTyY4TgGsP1K9leKawkBLdQ3Ty0S~ZTupbg60fnWoy-d-W81~zvuFgaNTY6SVcCfolAhpXEHB13DJZnGq~MkbU5pIqkcZASmVoTo9L~5UDZUJrSITIRhU1LBH9BU~i5gtQIQTbQ12yA88v5yWQ-emFN9g4PZQaMxvyFhwPeb7Ma~RMXmvcig3Vc1YPvgxSMKqe0uzhqZs0z~Xh0la4~8CWf0dXgyl5dVbCEPfqJJzkx-7TE2u7wxKxEAm7Sg68UhTSfdHeGbAE1VEA__)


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

# Discussion DONE
The current through the LED in circuits 1 and 2  are very similar. In circuit 1, we measured the current through the LED to be 11.27mA. In circuit 2, we measured the current through the LED to be 11.27mA. We measured VCE to be 0.12V, which is ten times smaller than the maximum voltage drop of 1.2V at saturation. This measured voltage drop indicated that we are not operating this transistor in the saturated region. In addition, we found the voltage drop across the transistor in the fast motor setting to be 0.274V. This value is slightly higher than the voltage drop across the transistor in the circuit that drove the LED. We found that voltage drop to be 0.19V. In the fast setting, we found the current through the motor to be 83.6mA. This measured current is much larger than the current through the LED, which was measured to be 10.4mA. If the switch was only barely able to meet the current requirements of the LED, the switch would require the transistor switch. The transistor acts as an amplified switch, which allows the lower-current signal to control the higher current motor.

# Conclusion DONE
In conclusion, we found the currents through the LED in circuits 1 and two to be very similar. In addition, we measured the VCE to be 0.12V, which is ten times lower than the saturation voltage. This indicates that the transistor is not operating in the saturated region. We found the voltage drop across the transistor to be 0.274V in the fast motor setting. This value is slightly higher than the voltage drop across the transistor in the circuit that drove the LED to be 0.19V. In addition, we found the current through the motor 83.6mA, which is much larger than the current through the LED. We found the current through the LED to be 10.4mA. All other measured values and calculations can be found in the Test Results section. 