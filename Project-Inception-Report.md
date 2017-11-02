## Project Overview 
### Title: 
Microphone Array Calibration using a 360 Degree Camera

### Description: 
Many acoustic signal processing algorithms exploit the small amplitude and time differences which exist when the same sound wave is observed by multiple microphones. Often these differences are assumed to originate from an overly simple model of sound propagation in which the microphones and their mounting do not interact with the sound field. However, mismatch between the assumed model and the real sound propagation limits the performance of the algorithms. Array calibration involves making measurements of the true sound propagation for a series of known sound source directions. Whilst the acoustic measurement itself is very quick, determining the ground truth position of the source can be difficult. The aim of this project is to develop a rapid method for calibrating microphone arrays where the ground truth direction is determined using a spherical camera. The effectiveness of the array calibration will be evaluated in terms of the improvement in performance of a typical beamforming algorithm. Many avenues exist for extending the scope of the project once an initial calibration procedure has been verified.

The project will use signal processing and Matlab and involve practical experiments. A mini-series of tutorials will be given in the autumn term as an introduction to acoustics for signal processing.

## Project Definition 
### A. Aims and Background Material 
#### Background: 
A microphone array calibration is often a tedious process where measurements of true sound propagations for a series of known sound source directions have to be made. To do so traditionally requires the determination of ground truth positions of sources at various position in a given space and the need to conduct such calibration with relatively large amount of space and set-up required. 

#### Aims
The overall aim of this project is to develop an effective and efficient method to calibrate the microphone arrays where the ground truth direction is determined using a spherical camera. Hence, this project aims to use image processing to produce a spherical harmonic domain representation of the array manifold as compared to utilising traditional methods of distance measurement. The effectiveness of the array calibration could then be validated by comparing simulation to measured results or predicting results of speakers placed in arbitrary positions. 

The idealised goal of this project is to improve the calibration process by simplifying the set up, making it portable and finally to automate the entire process. If successful, this project could automate and simplify the calibration of hearing aids in users' homes. 

### B. Student Summary of Project Deliverables, Fallbacks and Extensions 
#### Project Phase 1: Image Processing
1. Locate speakers in 3D space using a 360 spherical camera utilising OpenCV as a tool 
    1. Locate dots in terms of pixel locations 
    2. Map pixel locations in 360 degree camera to actual spatial position based on field of view and distance 
    3. Verify the mapping done by camera software; Alternative is to use the raw map and design an algorithm to stitch it. 

2. Identifying the time of arrival of signals 
    1. This will be first be done with the use of a sound card connected to the speaker, microphone array and a feedback loop. (The sound card measures the distance by calculating received signal delays). 
        - Speed of sound is affected by temperature and humidity 
    2. If possible, image processing can be done to determine the direction, position and distance instead 
    3. This will all be done with the help of a reference microphone 

#### Project Phase 2: Signal Processing; Integrating location into existing calibration method 
1. Determine if received signal is a spherical or planar wave at given frequency. (The higher the frequency, the more far-field the wave will be perceived to be (i.e more planar) at a given distance) 
2. Interpolate the tested sample points to model the entire domain (Distance as a function of direction) 
    1. Involves first ensuring the degree change between speakers and array manifold is exact 
    2. Based on samples taken, produce a spherical harmonic domain representation of the array manifold 
    3. Need to account for uncertainty in measurements - Compare between analytical and numerical method solution 
3. Upon obtaining the magnitude spherical harmonics plot, obtain phase spherical harmonics plot 

#### Known-Unknowns: 
1. It is unclear at the moment whether the image resolution of a 360 spherical camera is sufficient to accurately determine the distance of a speaker without the use of a sound card. 
2. It is unclear if the mapping of pixel locations to direction and position is going to be sufficiently accurate. 

#### Fall Back: 
1. To map and model the array in 2D space as opposed to 3D. 

#### Extensions: 
A possible reach goal is to design, fabricate and measure a novel array geometry. 

### C. Summary of Risks 
1. Time management 
2. Availability of space to make measurements over the duration of project 
3. Poor resolution of the 360 Spherical Camera 