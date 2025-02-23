# BAE305-SP25-Lab4
Elizabeth’s and Brynn's Lab 4 Report
# Laboratory Report for Lab 4 of BAE305 Spring 2024
# Lab 4 – Operational Amplifiers
* By: Brynn Cooper and Elizabeth Frericks
* Date Submitted: 2/24/2025

# Summary

The goal of this lab is to learn how to use operational amplifiers and construct basic amplifiers and signal conditioning circuits. We built inverting amplifying circuits, low moderate, high gain circuits, and a voltage following by measuring the characteristics of circuits. Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki.

# Materials
1. 9 Resistors
2. 2 Capacitors
3. LM741 Op Amp
4. Trimmer Potentiometer

# Assembly Procedures

1. Measure the actual value of each resistor and capacitor by putting the DMM red and black wire on either side of the resistor on the Ohm or Farad settings as appropriate.

**Part 1- Limits of Op-Amps**

2. Create an inverting op-amp circuit as shown below in Figure 2.
![image](https://github.com/user-attachments/assets/883e1c83-4876-4ff3-9e97-587ac2562829)

3. Create a moderate gain op-amp circuit as shown below in Figure 3. Set the function generator to 100mV and 2kHz and connect it to Vi. 

![image](https://github.com/user-attachments/assets/3bda8540-45b3-48fe-9960-d5fbcb392809)

4. Create a high-gain op-amp circuit as shown below in Figure 4. Set the function generator to 10mV and 2kHz.

![image](https://github.com/user-attachments/assets/54054544-c0a1-42f4-b7c5-74cff4f346d0)

**Part 2- Op Amps and Frequency Response**

5. Create a Voltage Follower Op-Amp Circuit as seen below in Figure 5. Set the function generator to 1V amplitude and 2 kHz frequency.

![image](https://github.com/user-attachments/assets/aa14099e-c2e9-4e81-8719-d2fc7276ddfb)

6. Create an Integration Op-Amp Circuit as seen below in Figure 6. 
![image](https://github.com/user-attachments/assets/42bbbfcb-05c6-4bce-b636-ae3852605d91)

7. Create a Differentiating Op-Amp Circuit as seen below in Figure 7. 
![image](https://github.com/user-attachments/assets/5f2161cb-104f-4947-8e25-52721b3e882d)


# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. 2 DC Power Supplies

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.


# Test Results

1. The results obtained for step 1.1 of this lab are shown in the table below.

**Resistor Values Table**
|Expected Value (&Omega;)|Measured Value (&Omega;)|Within Tolerance|
|----------|----------|----------|
|1K|0.984K|Yes|
|4.7K|4.624K|Yes|
|8.2K|8.15K|Yes|
|22K|21.66K|Yes|
|68K|66.9K|Yes|
|68K|66.6K|Yes|
|220K|218.9K|Yes|
|330K|327.2K|Yes|
|1.5M|1.502M|Yes|
  
2. The results obtained for step 1.2 of this lab are shown in the table below.

**Capacitor Values Table**
|Expected Value (nF)|Measured Value (nF)|Within Tolerance|
|----------|----------|----------|
|1|0.98|Yes|
|100|95.8|Yes|

3. The results obtained for step 1.3 of this lab are shown in the table below.

**Inverting Op Amp Vin Vs. Vout Table**
|Vin (V)|Vout (V)|
|----------|----------|
|-15|14.24|
|-14|14.09|
|-12|12.09|
|-5|5.063|
|0|0.026|
|5|-5.012|
|12|-12.10|
|14|-12.91|
|15|-12.92|

4. The results obtained for step 1.4 of this lab are shown in the table below.

**Inverting Op Amp Vin Vs. Vout Graph**
![image](https://github.com/user-attachments/assets/a525cfbd-1291-4032-99b5-b9c643a318d7)


5. The results obtained for step 1.5 of this lab are shown in the table below.

**Moderate Gain Op Amp Table**
|Measurement|Voltage (V)|
|----------|----------|
|Peak Amplitude of Blue Line |19 V|
|Peak Amplitude of Yellow Line|0.52 V|
|Gain|36.54 V|

6. The results obtained for step 1.6 of this lab are shown in the table below.

**High Gain Op Amp Table**
|Measurement|Voltage (V)|
|----------|----------|
|Peak Amplitude of Blue Line |17.20 V|
|Peak Amplitude of Yellow Line|0.02 V|
|Gain|860 V|

**Part 2- Op Amps and Frequency Response**

7. The results obtained for step 1.7 of this lab are shown in the table below.

**Voltage Follower Op Amp Vo vs. Vi Table**



8. The results obtained for step 1.8 of this lab, Part 2- Step 1: Collect Vo vs. Vi data of a Voltage Follower Op Amp Circuit, were not able to be completed as Dr. Sanabria and our group could not figure out what was wrong with the circuit and could not get results.


# Discussion

**Part 1- Limits of Op Amps**

**a. Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.**

Theoretical Gain is equal to Vo / Vi or R2/R1 in our case. The theoretical gain of Figure 3 is 330000/8200 = 40.24 V compared to the actual gain of 36.54 V. The theoretical gain of Figure 4 is 1.5M/1000 = 1500 V compared to the actual gain of 860 V. The voltage gain was about the same for the Moderate Gain Op Amp circuit but about half of what was expected in the High Gain Op-Amp circuit. The theoretical gain was 1500V, but our measured gain was 860V, proving that the performance was much less than expected. 

**b. Comment on the limits of op-amp circuits with respect to maximum output voltage.**

Since the resistor is 1.5 M, it's very inaccurate on the o-scope and therefore gives off an inaccurate answer. This explains why the theoretical gain didn't match the actual gain with the higher resistor.

**c. Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?**

Yes, the op-amps are symmetric. The positive voltage is equal to the negative voltage performance with the inverting and non-inverting.

**Part 2- Op Amps and Frequency Response**

**c. Did the integrating and differentiating circuits perform the mathematical operations expected?  Explain.**

The integrating circuit did not work but the differentiating one did. We know that the differentiating one worked because certain functions' derivatives were shown on the o-scope. For example, when the o-scope line was a triangle, the other line was a square which is the derivative. In the same fashion, when the line was a square the derivative was an impulse function, and when the line was a sine graph, the derivative was cosine.


Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean? Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.
