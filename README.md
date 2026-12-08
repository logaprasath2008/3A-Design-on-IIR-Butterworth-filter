# IIR-FILTER-DESIGN
# EXP 3 A: DESIGN OF LOW PASS BUTTERWORTH FILTER USING BILINEAR TRANSFORMATION TECHNIQUE

# AIM: 

# To perform design of Butterworth Filter Using Impulse Invariant and Bilinear Transformation Techniques using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
```
clc;  

clear;  

close;  

// Input specifications  

wp = input('Enter the pass band frequency (Radians)= ');  

ws = input('Enter the stop band frequency (Radians)= ');  

alphap = input('Enter the pass band attenuation (dB)= ');  

alphas = input('Enter the stop band attenuation (dB)= ');  

T = input('Enter the sampling time = ');  

// Convert digital frequencies to analog frequencies 

omegap = tan(wp/T);  

disp(omegap,'omegap=');  

omegas = tan(ws/T);  

disp(omegas,'omegas='); 

 // Calculate filter order  

N = log10(((10^(0.1*alphas))-1)/((10^(0.1*alphap))-1))/(2*log10(omegas/omegap));  

disp(N,'N=');  

N = ceil(N);  

disp(N,'Rounded value of N=');  

// Cutoff frequency  

omegac = omegas/((10^(0.1*alphas)-1)^(1/(2*N)));  

disp(omegac,'omegac='); 

 // Normalized Analog LPF  

disp('Normalized Analog LPF Transfer Function H(s)');  

Hs_normal = analpf(N,'butt',[0,0],1);  

disp(Hs_normal);  

// Analog Butterworth LPF 

 disp('Analog LPF Transfer Function H(s)');  

Hs = analpf(N,'butt',[0,0],omegac);  

disp(Hs);  

// Impulse Invariant Transformation  

Hz = dscr(Hs,T);  

disp('Digital LPF Transfer Function H(z)');  

disp(Hz); 

 // Frequency response  

HW = frmag(Hz,512); 

 w = 0:%pi/511:%pi;  

plot(w/%pi,abs(HW));  

xlabel('Normalized Digital Frequency');  

ylabel('Magnitude'); 

 title('Frequency Response of Butterworth IIR LPF using Impulse Invariant Method');
```

# MANUAL CALCULATION:

<img width="934" height="1599" alt="image" src="https://github.com/user-attachments/assets/b003edb7-801c-45b1-be15-b2cb4f61bb73" />

<img width="839" height="1600" alt="image" src="https://github.com/user-attachments/assets/9e6cac0e-88d8-4722-96fc-6163ec72fea2" />

<img width="1600" height="772" alt="image" src="https://github.com/user-attachments/assets/66903086-1168-4dd0-ab1b-fc85591ae2c3" />



# OUTPUT: 

<img width="1600" height="1041" alt="image" src="https://github.com/user-attachments/assets/68ce0e86-9886-4460-b7bc-515f35826f7d" />


# RESULT: 

Thus, design of Butterworth Low pass IIR filter waveforms were plotted and output was verified.

