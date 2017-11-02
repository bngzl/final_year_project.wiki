# Project Inception Report 
## Project Overview 
### Title: 
Microphone Array Calibration using a 360 Degree Camera

### Description: 
Many acoustic signal processing algorithms exploit the small amplitude and time differences which exist when the same sound wave is observed by multiple microphones. Often these differences are assumed to originate from an overly simple model of sound propagation in which the microphones and their mounting do not interact with the sound field. However, mismatch between the assumed model and the real sound propagation limits the performance of the algorithms. Array calibration involves making measurements of the true sound propagation for a series of known sound source directions. Whilst the acoustic measurement itself is very quick, determining the ground truth position of the source can be difficult. The aim of this project is to develop a rapid method for calibrating microphone arrays where the ground truth direction is determined using a spherical camera. The effectiveness of the array calibration will be evaluated in terms of the improvement in performance of a typical beamforming algorithm. Many avenues exist for extending the scope of the project once an initial calibration procedure has been verified.

The project will use signal processing and Matlab and involve practical experiments. A mini-series of tutorials will be given in the autumn term as an introduction to acoustics for signal processing.

## Project Definition 
### A. Aims and Background Material 
#### Background: 
A 

A microphone array calibration is often a tedious process where measurements of true sound propagations for a series of known sound source directions is made difficult by the determination of the ground truth position of the source (speaker). 

#### Aims
The overall aim of this project is to develop an effective and efficient method to calibrate the microphone arrays where the ground truth direction is determined using a spherical camera. Hence, this project aims to use image processing to produce a spherical harmonic domain representation of the array manifold as compared to utilising traditional methods of distance measurement. The effectiveness of the array calibration will then be validated by comparing simulation to measured results. Additionally, the 

### B. Student Summary of Project Deliverables, Fallbacks and Extensions 
#### Project Phase 1: 
1. Locate speakers in 3D space using a 360 spherical camera utilising OpenCV as a tool 
    1. Locate dots in terms of pixel locations 
    2. Map pixel locations in 360 degree camera to actual spatial position based on field of view and distance 
    3. Verify the mapping done by camera software; Alternative is to use the raw map and design an algorithm to stitch it. 

2. Integrate location function into existing methods to calibrate the microphone arrays 
    1. 

#### Project Phase 2: 



### C. Summary of Risks 
#### In Project Phase 1: 
1. Mapping done by camera software is inaccurate 
2. Locating done by OpenCV is not accurate enough for precise calibration of microphone array 

#### In Project Phase 2: 