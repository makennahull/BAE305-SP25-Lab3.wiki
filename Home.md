# Laboratory Report for Lab 3 of BAE305 Spring 2025
# Lab 3 – Let's Switch: Transistors as Switches
* By: Leah Moylan and Makenna Hull
* Date Submitted: February 14th, 2025

# Summary

The goal of this lab is to learn about transistors and diodes, more specifically, a bipolar junction transistor (BJT). In this lab, we controlled the current in a motor and an LED using a switch and a BJT. We found that the current through circuit elements was generally higher in the circuits with the transistor in comparison to the circuit with the LED connected directly to the switch. We also found that as the brightness of the LED increases, the current through the circuit also increases. 

# Materials 
- Resistors (2.2Ω, 270Ω, 1kΩ)
- An LED
- A sliding switch
- An electric motor
- A NTE 125 diode
- A 1kΩ trimmer potentiometer
- A TIP31C transistor 

# Assembly Procedures

### Circuit 1
1. We used the DMM to measure resistance of the three provided resistors.
- We set the DMM to resistance
- We placed one lead on each side of the resistor
- We recorded the measured resistances in Table 1

2. We built the circuit in Figure 1.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/lab 3 circuit 1.png">
</p>
<p align="center">
  <em>Figure 1. Circuit 1 Schematic (Picture from Lab 3 Manual, Canvas)</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/IMG_7354.jpg">
</p>
<p align="center">
  <em>Figure 2. Circuit 1 on Breadboard</em>
</p>

3. We measured the voltage at each test point in Figure 1.
- We set the DMM to voltage
- We connected the black lead to ground (T4)
- We connected the red lead to one test point at a time and recorded the voltage in Table 2 while the switch was on
- We repeated the above step with the switch off

4. We measured the voltage across three components in Figure 1.
- We set the DMM to voltage
- We placed one lead on either side of each component and recorded the voltage
- We recorded voltages in Table 3 for R1, LED1, and S1 with the switch on and with the switch off

5. We measured the current through LED1 in Figure 1.
- We set the DMM to current
- We connected the DMM in series with LED1 and recorded the current when the switch was on and when the switch was off

### Circuit 2
1. We built the circuit in Figure 3.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/lab 3 circuit 2.png">
</p>
<p align="center">
  <em>Figure 3. Circuit 2 Schematic (Picture from Lab 3 Manual, Canvas)</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/IMG_7359.jpg">
</p>
<p align="center">
  <em>Figure 4. Circuit 2 on Breadboard</em>
</p>

2. We measured the voltage at each test point in Figure 3.
- We set the DMM to voltage
- We connected the black lead to ground (T4)
- We connected the red lead to one test point at a time and recorded the voltage while the switch was on in Table 3
- We repeated the above step with the switch off

3. We measured the voltage across four components in Figure 3.
- We set the DMM to voltage
- We placed one lead on either side of each component and recorded the voltage
- We recorded voltages in Table 3 for R1, LED1, R2, and S1 with the switch on and with the switch off

4. We measured the current through LED1 and R2 in Figure 3.
- We set the DMM to current
- We connected the DMM in series with each component and recorded the current of each with the switch on and with the switch off in Table 3

### Circuit 3
1. We built the circuit in Figure 5.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/lab 3 circuit 3.png">
</p>
<p align="center">
  <em>Figure 5. Circuit 3 Schematic (Picture from Lab 3 Manual, Canvas)</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/IMG_7360.jpg">
</p>
<p align="center">
  <em>Figure 6. Circuit 3 on Breadboard</em>
</p>

2. We measured the voltage at each test point in Figure 5.
- We set the DMM to voltage
- We connected the black lead to ground (T4)
- We connected the red lead to one test point at a time and recorded the voltage in Table 4
- We completed the above steps at four levels of brightness for the LED (dim, midpoint 1, midpoint 2, and bright)
- We adjusted the brightness of the LED by turning the potentiometer

3. We measured the voltage across three components in Figure 5.
- We set the DMM to voltage
- We placed one lead on either side of each component and recorded the voltage
- We recorded voltages in Table 4 for R1, LED1, and R2 for each of the four LED brightness levels

4. We measured the current through LED1 and R2 in Figure 5.
- We set the DMM to current
- We connected the DMM in series with each component and recorded the current for each brightness level of the LED in Table 4

5. We calculated gain.
- We divided I<sub>C</sub> (the current through LED1) by I<sub>B</sub> (the current through R2) for each brightness level of the LED

6. We displayed I<sub>B</sub>, I<sub>C</sub>, gain, and V<sub>CE</sub> (voltage at T3) in Figure 9.
<p align="center">
<img width=91% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/lab 3 graph.png">
</p>
<p align="center">
  <em>Figure 9. Graph of I<sub>B</sub>, I<sub>C</sub>, gain, and V<sub>CE</sub> for Circuit 3</em>
</p>

### Circuit 4
1. We built the circuit in Figure 7.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/lab 3 circuit 4.png">
</p>
<p align="center">
  <em>Figure 7. Circuit 4 Schematic (Picture from Lab 3 Manual, Canvas)</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/IMG_7361.jpg">
</p>
<p align="center">
  <em>Figure 8. Circuit 4 on Breadboard</em>
</p>

2. We measured the voltage at each test point in Figure 7.
- We set the DMM to voltage
- We connected the black lead to ground (T4)
- We connected the red lead to one test point at a time and recorded the voltage in Table 5
- We completed the above steps at four speeds of the motor (slow, midpoint 1, midpoint 2, and fast)
- We adjusted the speed of the motor by turning the potentiometer

3. We measured the voltage across three components in Figure 7.
- We set the DMM to voltage
- We placed one lead on either side of each component and recorded the voltage
- We recorded voltages in Table 5 for R1, M1, and R2 for each of the four motor speeds

4. We measured the current through M1 and R2 in Figure 7.
- We set the DMM to current
- We connected the DMM in series with each component and recorded the current for each of the four motor speeds in Table 5

5. We calculated gain.
- We divided I<sub>C</sub> (the current through M1) by I<sub>B</sub> (the current through R2) for each motor speed

6. We displayed I<sub>B</sub>, I<sub>C</sub>, gain, and V<sub>CE</sub> (voltage at T3) in Figure 10.
<p align="center">
<img width=91% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/lab 3 led graph.png">
</p>
<p align="center">
  <em>Figure 10. Graph of I<sub>B</sub>, I<sub>C</sub>, gain, and V<sub>CE</sub> for Circuit 4</em>
</p>

# Test Equipment
1. Fluke 87 V DMM
2. Power Supply

# Test Procedures
How to connect the DMM in series to measure current
- We disconnected one leg of the component to be measured
- We disconnected the adjacent leg of the component adjacent to the component to be measured
- We placed one lead on each of the disconnected legs and recorded current
(Applies to Assembly Procedures for Circuit 1 - 5, Circuit 2 - 4, Circuit 3 - 4, and Circuit 4 - 4)

# Test Results
The results obtained for step 1.2 of this lab are shown in the table below.

**Table 1: Real values of the resistors**
|Resistor(nominal value)|Actual Value(&Omega;)|
|----------|----------|
|270|269|
|1k|.99k|
|2.2|2.3|


The results obtained for step 1.2 of this lab are shown in the table below.

**Table 2: Measurements in a Circuit with an LED directly connected to a switch****
|Test Point|Voltage (Switch On)|Voltage (Switch Off)|
|----------|----------|----------|
|T1|4.99|4.99|
|T2|1.81|4.99|
|T3|0.001|3.7|
|T4|0|0|
|Component|Voltage Across (Switch On)| Voltage Across (Switch Off)|
|R1|3.16|0|
|LED1|1.82|0.022|
|S1|0.002|3.7|
||Current Through (Switch On)| Current Through (Switch Off)|
|LED1|0.013|0|


The results obtained from step 3 of this lab are shown in the table below.

**Table 3:Measurements on a circuit with an LED Connected Through a Transistor**
|Test Point|Voltage (Switch On)|Voltage (Switch Off)|
|----------|----------|----------|
|T2|1.84|4.99|
|T3(V<sub>CE<sub/>)|0.024|3.7|
|T5(V<sub>BE<sub/>)|.701|.005|
|T6||4.98|.001|
|Component|Voltage Across (Switch On)|Current Through (Switch Off)|
|R1|3.1|0|
|LED1|1.81|.010|
|R2|4.28|0|
|S1|0|4.5|
||Current Through (Switch On)|Current Through (Switch Off)|
|LED1(I<sub>C</sub>)|.003|.003|
|R2(I<sub>B</sub>)|.001|.001|


The results obtained from step 4 of this lab are shown in the table below.

**Table 4: Controlling LED Current Using a Transistor**
|Test Point|Voltage (Dim LED)|Voltage (Midpoint 1)|Voltage (Midpoint 2)|Voltage (Bright LED| 
|----------|----------|----------|----------|----------|
|T2|4.78|1.85|1.83||1.83|
|T3 (V<sub>CE</sub>)|3.17|0.39|0.043|0.034|
|T5 (V<sub>BE</sub>)|.56|1.65|2.53|4.98|
|T6|.57|1.65|2.53|4.98|
|Component|Voltage Across (Dim LED)|Voltage Across (Midpoint 1)|Voltage Across (Midpoint 2)|Voltage Across (Bright LED)|
|R1|.19|3.13|3.15|3.16|
|LED1|1.62|1.81|1.81|1.81|
|R2|0.008|0.988|1.86|4.28|
||Current Through (Dim LED) Amps|Current Through (Midpoint 1)|Current Through (Midpoint 2)|Current Through (Bright LED)|
|LED1(I<sub>C</sub>)|0.005|0.001|0.002|0.01|
|R2(I<sub>B</sub>)|0.002|0.002|0.002|0.003|
|Gain(I<sub>C</sub>)|0.25|0.5|1|3.33|


The results obtained from step 5 of this lab are shown in the table below.

**Table 5: Controlling Motor Current and Speed Using a Transistor**
|Test Point|Voltage (Slow Motor)|Voltage (Midpoint 1)|Voltage (Midpoint 2)|Voltage (Fast Motor)|
|----------|----------|----------|----------|----------|
|T2|4.86|4.81|4.79|4.78|
|T3(V<sub>CE</sub>)|3.48|1.23|.22|0.1|
|T5(V<sub>BE</sub>)|0.66|0.68|0.69|0.71|
|T6|1.04|1.19|1.45|4.96|
|Component|Voltage Across (Slow Motor)|Voltage Across (Midpoint 1)|Voltage Across (Midpoint 2)|VOltage Across (Fast Motor)|
|R1|0.118|0.158|0.184|0.180|
|M1|1.42|3.58|4.56|4.64|
|R2|0.38|0.51|0.77|4.26|
||Current Through(Slow Motor)|Current Through (Midpoint 1)|Current Through (Midpoint 2)|Current Through(Fast Motor)|
|M1(I<sub>C</sub>)|0.005|0.008|0.02|0.03|
|R2(I<sub>B</sub>)|0.003|0.004|0.005|.006|
|Gain(I<sub>C</sub>/I<sub>B</sub>)|1.67|2|4|5|


# Discussion

When comparing circuits one and two, more specifically the current through the LED, you use tables 2 and 3. The current through the LED in Circuit One when the switch is off is 0 amps, while the current through the LED in Circuit Two when the switch is off is .003 amps. When the switch is on, the current through Circuit One is 0.013 amps, and the current through Circuit Two is 0.003amps. The second circuit includes not only the 270ohm resistor, switch, and LED, but also a transistor and 1k ohm resistor. This second circuit has a higher current through the circuit than circuit one. 

Compared to the measured V<sub>CE</sub> on the datasheet, which is listed as 1.2V at saturation, our V<sub>CE</sub> was measured to be 0.024V. This transistor is operating in the saturation region quite handily since 0.024 volts is much smaller than the maximum voltage drop from the saturation region.

The voltage drop (V<sub>CE</sub>) across the transistor when the motor is at the fast setting was measured to be 0.1 volts, which can be found in Table 5. The circuit with an LED driven by a transistor was Circuit Two, found in Table 3. The voltage drop for this circuit was measured to be 0.024. The voltage drop is larger in the circuit with the motor. 

With the fast setting, the current in the motor is 0.03 amps, as stated in Table 5. The LED circuit, where the LED was directly connected to the switch, was found to be 0.013 amps. Here, the current was higher in the circuit with the motor and transistor. This is thanks to the bipolar junction transistor, as it has a gain factor associated with it. This makes small input signals result in significantly larger current flows through the circuit. Motors are known to have a higher current requirement than LEDS. If the switch was barely able to support the LED, it would need the transistor switch to be able to support the motor as well. Since transistors amplify current, one would be needed for the LED and motor to operate in this scenario. 

# Conclusion

In summary, the aim of this lab was to learn how diodes and BJTs work and how to build circuits that contain them. In this lab, we measured voltages and currents across an LED, a BJT, and motor controlled in one case by a switch and in one case by a potentiometer. By using these different circuits, we learned that a transistor is required so the current requirement of the circuit meets the demands of the motor. Our tables also revealed that the current increases as the LED brightness increases and as the motor speed increases.  

In the future, it would be a good idea to tell the class what each leg of the potentiometer connects to at the beginning of the lab. It would also be wise to point out that the legs are very fragile so THEY don't break them.