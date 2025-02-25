# BAE305-SP25-Lab4
Elizabeth’s and Brynn's Lab 4 Report
# Laboratory Report for Lab 4 of BAE305 Spring 2024
# Lab 4 – Operational Amplifiers
* By: Brynn Cooper and Elizabeth Frericks
* Date Submitted: 2/24/2025

# Summary

The goal of this lab is to learn how to use operational amplifiers and construct basic amplifiers and signal conditioning circuits. We built inverting amplifying circuits, low moderate, high gain circuits, and a voltage following by measuring the characteristics of circuits. 

# Materials
1. 9 Resistors
2. 2 Capacitors
3. LM741 Op Amp
4. Trimmer Potentiometer

# Assembly Procedures

**Part 1- Limits of Op-Amps**

**Circuit 1: Inverting Op Amp Circuit**

1. First, we created an inverting op-amp circuit, as shown in the figure below. To create this circuit, we attached the op amp in series with the 68k resistor and the potentiometer. We also put the other 68k resistor in parallel with the op amp. Next, we connected the leads of the potentiometer and the ends of the op amp to both 15V and -15V from the two power supplies. The Op Amp was also connected to ground. 

![image](https://github.com/user-attachments/assets/883e1c83-4876-4ff3-9e97-587ac2562829)

Figure 1: Inverting Op-Amp Circuit from Lab Instructions

![image](https://github.com/user-attachments/assets/8c2cfa29-7e1c-465e-b89d-3a4f92895d6f)

Figure 2: Our Inverting Op Amp Circuit

**Circuit 2: Moderate Gain Op Amp Circuit**

2. Next, we created a moderate gain op-amp circuit as shown below in the figure below and set the function generator to 100mV and 2kHz. To create this circuit, we put the op amp in series with the 8.2k resistor. We also put a 330k resistor in parallel with the op amp and attached both ends of the op amp to the -15V and 15V power supply’s. The Op Amp was also connected to ground. 

![image](https://github.com/user-attachments/assets/3bda8540-45b3-48fe-9960-d5fbcb392809)

Figure 3: Moderate Gain Op Amp Circuit from lab instructions. 

![image](https://github.com/user-attachments/assets/eb1a62ac-6339-464a-9933-10c6e5457519)

Figure 4: Our Moderate Gain Op Amp Circuit Setup

**Circuit 3: High Gain Op Amp Circuit**

3. Next, we created a high-gain op-amp circuit as shown below and set the function generator to 10mV and 2kHz. We constructed this circuit the same way as the one above, but the 330 ohm resistor was replaced by a 1.5M resistor, and the 8.2k resistor was replaced by a 1k resistor. 

![image](https://github.com/user-attachments/assets/54054544-c0a1-42f4-b7c5-74cff4f346d0)

Figure 5: High-gain op-amp circuit from lab instructions. 

![image](https://github.com/user-attachments/assets/e0c4da9a-f815-4a83-afb6-bd4131dc24eb)

Figure 6: High gain op amp circuit setup. 


**Part 2- Op Amps and Frequency Response**

**Circuit 4: Voltage Follower Op Amp**

4. Next, we created a Voltage Follower Op-Amp Circuit as seen below and set the function generator to 1V amplitude and 2 kHz frequency. To create this circuit, we put the op amp in series with a 68k resistor and attached the ends of the op amp to 15V and -15V. We added a wire that looped from the negative terminal of the op amp to the terminal where we measured Vout to create the loop. 

![image](https://github.com/user-attachments/assets/aa14099e-c2e9-4e81-8719-d2fc7276ddfb)

Figure 7: Voltage Follower Circuit from lab instructions

![image](https://github.com/user-attachments/assets/cfb71966-9e4f-4291-aec0-714074564ae8)

Figure 8: Our Voltage Follower Circuit

**Circuit 5: Integration Op Amp Circuit**

5. Next, we created an Integration Op-Amp Circuit as seen below. To create this circuit, we put the op amp in series with the 22k resistor and attached its ends to 15V and -15V. Then, we put the 1nF capacitor and the 220k resistor in parallel with the op amp. The positive terminal of the op amp was connected to ground. 

![image](https://github.com/user-attachments/assets/42bbbfcb-05c6-4bce-b636-ae3852605d91)

Figure 9: Integration Op-amp circuit from lab instructions

**Circuit 6: Differentiating Op Amp Circuit**

6. Finally, we created a Differentiating Op-Amp Circuit as seen below. We assembled this circuit the same way as circuits 2 and 3, but we put a 4.7k resistor in parallel and a 100nF capacitor in series with the op amp. 
 
![image](https://github.com/user-attachments/assets/5f2161cb-104f-4947-8e25-52721b3e882d)

Figure 10: Differentiating Op-Amp Circuit from lab instructions

# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. 2 DC Power Supplies

# Test Procedures

1. Measure the actual value of each resistor and capacitor by putting the DMM red and black wire on either side of the resistor on the Ohm or Farad settings as appropriate.

**Part 1: Limits of Op Amps**

**Inverting Op Amp Circuit**

2. Next, we measured the Vo vs. Vi values. We adjusted the potentiometer to change the input voltage to -15V, -14V, -12V, -5V, 0V, 5V, 12V, 14V, and 15V and measured the corresponding output voltage. We measured the input voltage by attaching the red wire of the DMM to the lead of the resistor closest to the potentiometer and the black wire to ground. We measured the output voltage by attaching the red wire of the DMM to the lead of the resistor closest to the inverting amplifier and the black wire to ground. 

**Moderate Gain Op Amp Circuit**

3. Next, we used the function generator and oscilloscope to plot Vi and Vo of our second circuit. We set the function generator to 100mV and 2kHz and attached the two wires from the function generator to Vin of the circuit and ground to supply power to the circuit. Next, we attached the wires of the oscilloscope to Vin and Vout so we could graph them. To attach the oscilloscope to Vi, we attached the first wire to the lead of the 1k resistor that was connected to power (the function generator). To attach the oscilloscope to Vo, we attached it to the lead of the 1.5M resistor that was closest to the op amp. 

**High Gain Op Amp Circuit**

4. Next, we set the function generator to 10mV and 2kHz and set up the function generator and oscilloscope the same way as the step above to measure Vin and Vout of the high gain op amp circuit. 

**Part 2 - Op Amps and Frequency Response** 

**Voltage Follower Op Amp Circuit**

5. Next, we measured Vo and Vin of the voltage follower circuit that we assembled. We set up the function generator and the oscilloscope the same way and set the function generator to 1V and 2kHz. We attached the first wire of the oscilloscope to Vi, which was between the function generator wire and the 68k resistor. We attached the second wire to Vo, which was next to the voltage follower wire. 

**Integration Op Amp Circuit**

6. Next, we set the function generator to 1V and 4kHz and tried to measure Vo and Vi of the integration op amp circuit. We attached the first oscilloscope wire to the lead of the 22k resistor closest to power to measure Vin. We attached the second oscilloscope wire to the row where the 220k resistor, capacitor, and op amp were attached to measure Vout. Unfortunately, we couldn't get the measurements on the oscilloscope to look the right way, even though we tried many times and had Dr. Jarro check our circuit. 

**Differentiating Op Amp Circuit**

7. Finally, we set the function generator to 1kHz and 2V and tried to measure Vi and Vo of the final circuit. We attached the first wire of the oscilloscope to the lead of the capacitor closest to the power to measure Vi. We attached the second wire of the oscilloscope to the second lead of the 4.7k resistor to measure Vo. Unfortunately, we were also not able to get the right results from measuring this circuit. 

# Test Results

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
  

**Capacitor Values Table**
|Expected Value (nF)|Measured Value (nF)|Within Tolerance|
|----------|----------|----------|
|1|0.98|Yes|
|100|95.8|Yes|

**Part 1 - Limits of Op Amps**

**Circuit 1: Inverting Op Amp Circuit**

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

**Inverting Op Amp Vin Vs. Vout Graph**

![image](https://github.com/user-attachments/assets/a525cfbd-1291-4032-99b5-b9c643a318d7)

Graph 1: Inverting Op Amp Vin vs. Vout

**Circuit 2: Moderate Gain Op Amp**

**Moderate Gain Op Amp Table**
|Measurement|Voltage (V)|
|----------|----------|
|Peak Amplitude of Blue Line |19 V|
|Peak Amplitude of Yellow Line|0.52 V|
|Gain|36.54 V|

![image](https://github.com/user-attachments/assets/e53bfcc8-6532-47b7-b01e-c1598c027940)

Figure 11: Moderate gain op amp oscilloscope readings. 

**Circuit 3: High Gain Op Amp**

**High Gain Op Amp Table**
|Measurement|Voltage (V)|
|----------|----------|
|Peak Amplitude of Blue Line |17.20 V|
|Peak Amplitude of Yellow Line|0.02 V|
|Gain|860 V|

![image](https://github.com/user-attachments/assets/9f540477-13b2-4012-98d5-0e1dfb548313)

Figure 12: High gain op amp oscilloscope readings. 

**Part 2- Op Amps and Frequency Response**

**Circuit 4: Voltage Follower Op Amp**

**Voltage Follower Op Amp Vo vs. Vi Table**
|Amplitude of Vi (V)|Amplitude of Vo (V) |Frequency (kHz)|
|----------|----------|----------|
| 3.920 | 3.740 | 57 |

* Note: We could not get more data as something was wrong with our o-scope and Dr. Jarro and our group could not figure out what was wrong. However, we can assume that Vo and Vi would equal around the same voltage as you increase the frequency of the function generator. Below is a picture of our o-scope readings.

![image](https://github.com/user-attachments/assets/36388bd8-02e2-4d16-85c8-ebe29b487c9b)

Figure 13: Voltage Follower O-scope Readings

**Circuits 5 and 6: Integrating Op Amp and Differentiating Op Amp**

8. The results obtained for step 1.8 of this lab, Part 2- Step 2: Construct an integrating op amp circuit, were not able to be completed as Dr. Jarro and our group could not figure out what was wrong with the circuit and could not get results.

![image](https://github.com/user-attachments/assets/de7e18ca-8bb7-4e1c-90bc-52dde99e74cf)

Figure 14: Oscilloscope output 

9. The results obtained for step 1.9 of this lab are shown in the table below.

**Differentiating Op Amp Circuit**
|Input Waveform|Output Waveform |
|----------|----------|
| Sine| Cosine |
| Square | Impulse Function |
| Triangle | Square |

![image](https://github.com/user-attachments/assets/ef8fd343-d7c5-410a-9938-20d84d1a0f4a)

Figure 15: Differentiating O-scope Readings for a Square Input Waveform

# Discussion

**Part 1- Limits of Op Amps**

**a. Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.**

Theoretical Gain is equal to Vo / Vi or R2/R1 in our case. The theoretical gain of Figure 3 is 330000/8200 = 40.24 V compared to the actual gain of 36.54 V. The theoretical gain of Figure 4 is 1.5M/1000 = 1500 V compared to the actual gain of 860 V. The voltage gain was about the same for the Moderate Gain Op Amp circuit but about half of what was expected in the High Gain Op-Amp circuit. The theoretical gain was 1500V, but our measured gain was 860V, proving that the performance was much less than expected. 

**b. Comment on the limits of op-amp circuits with respect to maximum output voltage.**

Since the resistor is 1.5 M, it's very inaccurate on the o-scope and therefore gives off an inaccurate answer. This explains why the theoretical gain didn't match the actual gain with the higher resistor. This is because the output voltage can never exceed the positive voltage supply rail.

**c. Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?**

Yes, the op-amps are symmetric. The positive voltage is equal to the negative voltage performance with the inverting and non-inverting. This is because the op-amp has matching transistors for both the positive and negative voltages.

**Part 2- Op Amps and Frequency Response**

**c. Did the integrating and differentiating circuits perform the mathematical operations expected?  Explain.**

The integrating circuit did not work but the differentiating one did for our group. We know that the differentiating one worked because certain functions' derivatives were shown on the o-scope. For example, when the o-scope line was a triangle, the other line was a square which is the derivative. In the same fashion, when the line was a square the derivative was an impulse function, and when the line was a sine graph, the derivative was cosine.


One design decision that had an impact on the results was to measure the actual values of the resistors. Even though this is a simple and often overlooked task, we found the actual resistor values were slightly different from the projected values, and this led to different values in the theoretical vs. measured gains. In this lab, we also encountered difficulties in getting the Integrating Op Amp Circuit to work, which highlights just how many factors need to be checked to make a working circuit, and that just one small error can cause the whole circuit to be faulty.

# Conclusion

In summary, we analyzed the behavior of op-amps in a variety of different circuit configurations such as inverting amplifiers, voltage followers, and frequency response circuits. One result we found was that the op-amp had limitations at high gain settings, leading to lower-than-expected output voltages. Another result we found was that a differentiating op-amp was that the output waveform was the derivative of the input waveform.
