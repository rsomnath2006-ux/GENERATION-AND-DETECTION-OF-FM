# GENERATION-AND-DETECTION-OF-FM
# AIM:
To write a program for Frequency Modulation and Demodulation using SCILAB and to observe and measure the frequency deviation and the modulation index of FM.

# EQUIPMENTS REQUIRED

•	Computer with i3 Processor

•	SCI LAB

# THEORY:
Frequency modulation is a type of modulation in which the frequency of the high frequency (carrier) is varied in accordance with the instantaneous value of the modulating signal.

FREQUENCY DEVIATION f and MODULATION INDEX m f :

The frequency deviation f represents the maximum shift between the  modulatedsignal
frequency, over and under the frequency of the carrier.

We define modulation index m f the ratio between f and the modulating frequency

m= f / fm


FREQUENCY MODULATION GENERATION:

The circuits used to generate a frequency modulation must vary the frequency of a high frequency signal (carrier) as function of the amplitude of a low frequency signal (modulating signal). In practice there are two main methods used to generate FM.
# Algorithm
1.	Define Parameters:

  	•	Fs: Sampling frequency.

  	•	T: Duration of the signal.

  	•	Fc: Carrier frequency.

  	•	Fm: Frequency of the modulating signal.

  	•	Beta: Modulation index, which controls the extent of frequency deviation.

2.	Generate Signals:

  	•	modulating_signal: Sinusoidal signal used for modulation.

  	•	carrier_signal: The high-frequency carrier signal.

  	•	modulated_signal: FM modulated signal calculated by varying the carrier frequency according to the modulating signal.

3.	FM Modulation:

  	•	Modulated_signal is obtained by modulating the carrier signal with the modulating signal.
 
4.	FM Demodulation:

  	•	Differentiation: Computes the derivative of the modulated signal to extract frequency variations.

  	•	Envelope Detection: Takes the absolute value to retrieve the envelope of the signal.

  	•	Low-pass Filtering: Applies a Butterworth low-pass filter to smooth the envelope and recover the original modulating signal.

5.	Visualization:

    •	Plots the modulating signal, carrier signal, FM modulated signal, and demodulated signal for analysis.


# PROCEDURE

•	Refer Algorithms and write code for the experiment.

•	Open SCILAB in System

•	Type your code in New Editor

•	Save the file

•	Execute the code

•	If any Error, correct it in code and execute again 

Verify the generated waveform using Tabulation and Model Waveform

# MODEL GRAPH:

<img width="512" height="365" alt="image" src="https://github.com/user-attachments/assets/2dad8cde-e734-4c97-bfe2-9f7c3619cfea" />


# OUTPUT WAVEFORM: 

<img width="756" height="720" alt="FM graph" src="https://github.com/user-attachments/assets/a1f712bb-db48-4dc2-9652-90ec1c043c32" />


# TABULATION:

<img width="1600" height="961" alt="FM table" src="https://github.com/user-attachments/assets/26fb0fa8-8627-4450-b133-f4bae03c47dc" />



# CALCULATION:

<img width="1204" height="1600" alt="FM calculation" src="https://github.com/user-attachments/assets/454e914b-4fed-4e2a-853e-986cd0fd1567" />

 
# RESULT:
Thus the frequency modulation and demodulation is successfully done and the output is experimentally verified.
