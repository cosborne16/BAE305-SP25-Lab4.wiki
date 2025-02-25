# Lab 4 –  Go Big: Operational Amplifiers

*By: Chloe Osborne and Emily Mallory*

**Submitted 2/17/2025** 

# Introduction/Summary 

*Lab 4- Go Big: Operational Amplifiers* was focused on learning the basics of what operational amplifiers are and how to use them in a basic circuit. In building these circuits, we used the Op Amps in our circuits along with more than one function generator, multiple resistors, a potentiometer, and looking at signals using the O-scope.

The lab was constructed into two parts, part one being focused on Limits of Op Amps and part two being focused on Op Amps and frequency response. Part 1 shows the limits of Op Amps in having you build . Part two consists of four steps, but we ran out of time and were only able to complete step one. In this step one of part two . Parts two through four were . What we completed of the lab showed us that 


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

![image](https://github.com/user-attachments/assets/5fcaabbe-e36b-4444-a09b-17eb68db110c)

> Picture 1; Digital Multimeter

![image](https://github.com/user-attachments/assets/7c5b3c0d-f65d-48a7-b4dc-be388d02f821)

> Picture 2; DC Power Supply

![image](https://github.com/user-attachments/assets/4a82cc65-a926-4547-b71a-6435d7afbe46)

> Picture 3; Function Generator

![image](https://github.com/user-attachments/assets/f3aefab3-d2cc-4db1-b684-d374d4fbdd32)

> Picture 4; Oscilloscope

![image](https://github.com/user-attachments/assets/0ed53e88-3a29-4273-b545-af2c2ec70d9b)

> Picture 5; All other testing materials: Breadboard, Resistors, Capacitors, an LM741 Op Amp, potentiometer


# Test Procedures 

# Part 1: Limits of Op-Amps

### Step 1: Construct the unity gain inverting op amp circuit shown in the figure below. 


![image](https://github.com/user-attachments/assets/0c86186b-c97f-493a-871d-27d810406569)

> Figure 1; Inverting Op-Amp Circuit

![image](https://github.com/user-attachments/assets/60eafc22-cb47-46e7-8f4e-81c4dcc86b07)

> Picture 6; Circuit 1 built
 

### Step 2: Construct the moderate gain inverting op amp circuit shown in Figure 3.  Connect the function generator to Vi and use the oscilloscope to plot Vi in channel 1 and Vo in channel 

![image](https://github.com/user-attachments/assets/7f2f76cc-155b-433f-8d0d-d76e4a36215e)

> Figure 2; Moderate Gain Op-Amp Circuit

### Step 3: Construct the high-gain inverting op amp circuit shown in Figure 4.  Perform similar tests as in step 2 and record the data  

![image](https://github.com/user-attachments/assets/3c6459c8-cff9-425a-a0c9-721d45508d56)

> Figure 3; High Gain Op-Amp Circuit


# Part 2: Op Amps and Frequency Response

### Step 1:Check to see that the input and output voltage is the same.  Collect Vo vs. Vi data by connecting the function generator to Vi and the oscilloscope to Vi and Vo. Estimate the gain for this circuit. Increase the frequency to find out and record the frequency limit for the 741 op amp.   

![image](https://github.com/user-attachments/assets/d24a36aa-70fb-4266-a202-7c103d657def)

> Figure 4; Voltage Follower Op Amp Circuit

#### We did not get to steps 2-4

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

 
![image](https://github.com/user-attachments/assets/26238db7-00be-49c2-a95a-25bf590227fe)

> Table 3; Measured gain and Calculated Gain using Oscilloscope in high gain op-amp circuit.

# Part 2: Op Amps and Frequency Response



### 1. The results obtained for part 2 step 1 of this lab are shown in the table below. The circuit shown in Figure 4 was built and the Vout and Vin were measured. The gain calculated for the circuit is 1.


 
![image](https://github.com/user-attachments/assets/c0ca6bb6-7011-4c7a-8163-4b3865c18a10)

> Table 4; Vin and Vout of voltage follower op amp circuit measured with oscilloscope.


### We did not get to steps 2-4.
 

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

Overall, in *Lab 4- Go Big: Operational Amplifiers*, we were tasked with building several simple circuits using Op Amps and to learn how different circuits modify the operation of an Op Amp. We measured voltages   . Op Amps let us   . Each step of this lab allowed us to    . Through our measurements, we observed that   .

The importance of . Op Amps help .  By understanding Op Amps behavior. 

