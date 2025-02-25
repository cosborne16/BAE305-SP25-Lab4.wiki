# Lab 4 –  Go Big: Operational Amplifiers

 

*By: Chloe Osborne and Emily Mallory*

 

**Submitted 2/17/2025** 

 

# Introduction/Summary 

Description 

 

# Materials 

•	A Bread Board

•	Two DC Power supplies

•	A Digital Multimeter

•	A Function Generator

•	An Oscilloscope

•	Resistors: 1 kΩ, 4.7 kΩ, 8.2 kΩ, 22 kΩ, two 68 kΩ, 220 kΩ, 330 kΩ, 1.5 MΩ

•	Capacitors: 1nF and 100 nF

•	An LM741 Op Amp

•	A 10 kΩ trimmer potentiometer


 

 

> Picture 1; Digital Multimeter


 
> Picture 2; DC Power Supply



> Picture 3; Function Generator



> Picture 4; Oscilloscope

 

> Picture 5; All other testing materials: Breadboard, Resistors, Capacitors, an LM741 Op Amp, potentiometer
 

# Test Procedures 

 Task: Build several simple circuits using Op Amps and to learn how different circuits modify the operation of an Op Amp.                                                                       

  
# Part 1: Limits of Op-Amps

 

### Step 1 

 
![image](https://github.com/user-attachments/assets/0c86186b-c97f-493a-871d-27d810406569)

> Figure 1; Inverting Op-Amp Circuit

 

### Step 2 



 
![image](https://github.com/user-attachments/assets/7f2f76cc-155b-433f-8d0d-d76e4a36215e)

> Figure 2; Moderate Gain Op-Amp Circuit

 

 

### Step 3 


 
![image](https://github.com/user-attachments/assets/3c6459c8-cff9-425a-a0c9-721d45508d56)

> Figure 3; High Gain Op-Amp Circuit

 

# Part 2: Op Amps and Frequency Response

### Step 1



![image](https://github.com/user-attachments/assets/d24a36aa-70fb-4266-a202-7c103d657def)

> Figure 4; Voltage Follower Op Amp Circuit



#### Did not make it to steps 2-4



# Results 

  
# Part 1: Limits of Op-Amps


![image](https://github.com/user-attachments/assets/6d13d9a2-2ad5-4a93-babb-83242f177e75)

> Table 1; Measurements of Resistors 



### 1. The results obtained for part 1 step 1 of this lab are shown in the table below. The circuit shown in Figure 1 above was built and the Vout and Vin values were measured while adjusting the potentiometer between the values -15V and 15V. The values from the table and graph show that when an inverting op amp circuit is built, the voltage in and the voltage out have an inverse relationship.


![image](https://github.com/user-attachments/assets/f80bd981-c1b2-44be-9f12-8ed6353c9eea)

> Table 2; Vo vs. Vi Data when adjusting potentiometer


![image](https://github.com/user-attachments/assets/4476dd4f-5468-4690-a88a-2c2e3f29e4fc)

> Graph 1; Graph of data derived from Vo vs Vi Table



### 2. The results obtained for part 1 step 2 of this lab are shown in the table below. The circuit shown in Figure 2 was built and the Vout and Vin were measured. The gain measured is approximately 35.88, while the calculated gain is approximately 40.24. The error between the gains is approximately 10.8%.

 
![image](https://github.com/user-attachments/assets/4dc12db6-47b4-45de-b31d-fd43f6dd4321)

> Table 2; Measured gain and Calculated Gain using Oscilloscope in moderate gain op-amp circuit.

 

### 3. The results obtained for part 1 step 3 of this lab are shown in the table below. The circuit shown in Figure 3 was built and the Vout and Vin were measured. The gain measured is approximately 39.04, while the calculated gain is approximately 1500. The error between these measurements is approximately 97.4%, which can be due to many things while will be discussed later in discussion questions.

 
![image](https://github.com/user-attachments/assets/2b14a8e6-e0d7-498d-915a-a33c6d6168bc)

> Table 3; Measured gain and Calculated Gain using Oscilloscope in high gain op-amp circuit.

# Part 2: Op Amps and Frequency Response



### 1. The results obtained for part 2 step 1 of this lab are shown in the table below. The circuit shown in Figure 4 was built and the Vout and Vin were measured. The gain calculated for the circuit is 1.


 
![image](https://github.com/user-attachments/assets/c0ca6bb6-7011-4c7a-8163-4b3865c18a10)

> Table 4; Vin and Vout of voltage follower op amp circuit measured with oscilloscope.


### Didn't get to steps 2-4.
 


 

# Discussion 

### Part 1:

### Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain. 

The performance of the moderate gain amplifier circuit compared to its expected theoretical performance with regards to gain was moderately close. The measured gain was 35.88, while the calculated gain was 40.24. The error for these two gains is 10.8%, which is a small discrepancy and overall shows that the moderate gain op amp performed as expected. The performance of the high gain amplifier compared to its expected theoretical performance with regards to gain was not as expected. The measured gain was 39.04, which is far lower than the calculated gain, which was 1500. This provides a 97.4% error. This may be due to the frequency the op amp is being tested at, or simply due to human error.


### Comment on the limits of op-amp circuits with respect to maximum output voltage. 
The maximum output voltage is limited by the power supply rails. In this case, the op-amp is powered by ±15V, meaning Vo cannot exceed +15V or -15V, even if the theoretical calculation suggests a higher value. In this high gain circuit, the theoretical output should be Vo = 1500 * 0.712 = 1068V. However, the op amp cannot produce voltages beyond ±15V. This will distort the waveform, and provide a sine wave that is not as clean.

### Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance? 
The LM741 op amps are not perfectly symmetric in terms of positive vs. negative voltage measurements. The LM741 does not provide an exact ±15V output measurement even if powered by ±15V. The output is limited to around ±13V to ±14V due to internal voltage drops. The positive and negative output swings are often not exactly equal, leading to small offsets.

### Part 2:

### Did the integrating and differentiating circuits perform the mathematical operations expected?  Explain.  
While we did not completely finish part 2 of this lab, the voltage follower op amp circuit did behave as expected. The theoretical gain was supposed to be 1, and when we measured the values using the oscilloscope, Vo and Vin measured the same, so the gain ended up being 1. 

# Conclusion 

 

Description 

 
