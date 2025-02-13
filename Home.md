# Laboratory Report for Lab 3 of BAE305 Spring 2024
# Lab 3 – Let's Switch: Transistors as Switches
* By: Leah Moylan and Makenna Hull
* Date Submitted: February 17th, 2025

# Summary
Lab goal; summary of work performed; summary of outcome
The goal of this lab is to learn about transistors and diodes, more specifically, a bipolar junction transistor (BJT). In this lab, we controlled the current in a motor and an LED using a switch and a BJT. 

# Materials 
- Resistors (2.2Ω, 270Ω, 1kΩ)
- An LED
- A sliding switch
- An electric motor
- A NTE 125 diode
- A 1kΩ trimmer potentiometer
- A TIP31C transistor 

# Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.

### Circuit 1
1. We used the DMM to measure resistance of the three provided resistors.
- We set the DMM to resistance.
- We placed one lead on each side of the resistor.
- We recorded the measured resistance.

2. We built the circuit in Figure 1.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/lab 3 circuit 1.png">
</p>
<p align="center">
  <em>Figure 1. Circuit 1 Schematic</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/IMG_7354.jpg">
</p>
<p align="center">
  <em>Figure 2. Circuit 1 on Breadboard</em>
</p>
IMG_7354.jpg

3. We measured the voltage at each test point in Figure 1.
- We set the DMM to voltage
- We connected the black lead to ground (T4)
- We connected the red lead to one test point at a time and recorded the voltage in Table 1?????? while the switch was on
- We repeated the above step with the switch off

4. We measured the voltage across three components in Figure 1.
- We set the DMM to voltage
- We placed one lead on either side of each component and recorded the voltage
- We recorded voltages in Table 1???? for R1, LED1, and S1 with the switch on and with the switch off

5. We measured the current through LED1 in Figure 1.
- We set the DMM to current
- We disconnected the leg of the LED1 closest to R1
- We placed one lead on the disconnected leg and one lead on the end of R1 closest to the LED and recorded the current with the switch on and with the switch off in Table 1????

### Circuit 2
1. We built the circuit in Figure 3.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/lab 3 circuit 2.png">
</p>
<p align="center">
  <em>Figure 3. Circuit 2 Schematic</em>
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
- We connected the red lead to one test point at a time and recorded the voltage while the switch was on in Table 2???
- We repeated the above step with the switch off

3. We measured the voltage across four components in Figure 3.
- We set the DMM to voltage
- We placed one lead on either side of each component and recorded the voltage
- We recorded voltages in Table 2???? for R1, LED1, R2, and S1 with the switch on and with the switch off

4. We measured the current through LED1 and R2 in Figure 3.
- We set the DMM to current
- We connected the DMM in series with each component and recorded the current of each with the switch on and with the switch off in Table 2????

### Circuit 3
1. We built the circuit in Figure 5.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/lab 3 circuit 3.png">
</p>
<p align="center">
  <em>Figure 5. Circuit 3 Schematic</em>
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
- We connected the red lead to one test point at a time and recorded the voltage in Table 3???
- We completed the above steps at four levels of brightness for the LED (dim, midpoint 1, midpoint 2, and bright)
- We adjusted the brightness of the LED by turning the potentiometer

3. We measured the voltage across three components in Figure 5.
- We set the DMM to voltage
- We placed one lead on either side of each component and recorded the voltage
- We recorded voltages in Table 3???? for R1, LED1, and R2 for each of the four LED brightness levels

4. We measured the current through LED1 and R2 in Figure 5.
- We set the DMM to current
- We connected the DMM in series with each component and recorded the current for each brightness level of the LED in Table 3????

5. We calculated gain.
- We divided I<sub>C</sub> (the current through LED1) by I<sub>B</sub> (the current through R2) for each brightness level of the LED

### Circuit 4
1. We built the circuit in Figure 7.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab3/blob/main/lab 3 circuit 4">
</p>
<p align="center">
  <em>Figure 7. Circuit 4 Schematic</em>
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
- We connected the red lead to one test point at a time and recorded the voltage in Table 3???
- We completed the above steps at four speeds of the motor (slow, midpoint 1, midpoint 2, and fast)
- We adjusted the speed of the motor by turning the potentiometer

3. We measured the voltage across three components in Figure 7.
- We set the DMM to voltage
- We placed one lead on either side of each component and recorded the voltage
- We recorded voltages in Table 3???? for R1, M1, and R2 for each of the four motor speeds

4. We measured the current through M1 and R2 in Figure 7.
- We set the DMM to current
- We connected the DMM in series with each component and recorded the current for each of the four motor speeds in Table 3????

5. We calculated gain.
- We divided I<sub>C</sub> (the current through M1) by I<sub>B</sub> (the current through R2) for each motor speed

6. We displayed I<sub>B</sub>, I<sub>C</sub>, gain, and V<sub>CE</sub> (voltage at T3) in Figure 9

INSERT GRAPH HERE????? (question 5d on 4th circuit)

# Test Equipment
1. Fluke 87 V DMM
2. Power Supply

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.



# Test Results
The results obtained for step 1.2 of this lab are shown in the table below.

**Table 1: Real values of the resistors**
|Resistor(nominal value)|Actual Value(&Omega;)|
|----------|----------|
|270|269|
|1k|.99k|
|2.2|2.3|

2. The results obtained for step 1.2 of this lab are shown in the table below.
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
|T3(VCE)|0.024|3.7|
|T5(VBE)|.701|.005|
|T6||4.98|.001|
|Component|Voltage Across (Switch On)|Current Through (SWitch Off)|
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

3. The code we wrote had several bugs but with some help we made it work. The values displayed for the sensor measurement were XX.XX for a physical distance of XX.XX

# Discussion
Answer every the lab questions in this section. You should do it within a written paragraph like the next one.

We were able to measure all the resistors and found out that only R5's value was not within the tolerance as shown in table X

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.