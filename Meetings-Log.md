## Meeting 1 (18 Oct 17) 
### Content: 
1. Familiarise self with OpenCV and Python 
2. Track and determine location of coloured dots in space 

### To Do: 
1. ~~Set up relevant environments~~
2. ~~Set up version control environment (Git)~~
3. ~~Isolate coloured dots in OpenCV~~
4. ~~Track coloured dots using contours~~ 
5. ~~Determine pixel location of contours~~
6. Map pixel size to relative distance of dots from camera 

***

## Meeting 2 (2 Nov 17) 
### Content: 
1. Went through Project Inception Report 
2. Briefed on the second part of project and overall picture of calibration process 

### To Do: 
#### Technical: 
1. ~~Track coloured dots using contours~~ 
2. ~~Determine pixel location of contours~~ 
3. ~~Map pixel size to relative distance of dots from camera~~ 

#### Administrative: 
1. ~~Complete Project Inception Report (Deadline: 6 Nov)~~ 
2. ~~Schedule interview with Second Marker~~ 
3. ~~Draft a proposed project Gantt Chart~~ 

*** 
## Meeting 3 (16 Nov 17) 
Continue with efforts  

## Meeting 4 (6 Dec 17) 
### Content: 
1. Update on progress for contour detection and its robustness 

### To Do: 
#### Technical 
1. Wrapping detection into functions with toolbox 
2. Add in Tracking Feature 
    - Basic: getPosition
    - Advanced: Start tracking, Stop tracking - get vector
    - Complex: Start tracking, getPosition, Stop tracking 

*** 
## Meeting 5 (18 Jan 18) 
### Content: 
1. Discussion on Interim Report 
2. Received RICOH Theta V Camera

### To Do: 
1. Complete Interim Report
2. Source for additional readings on Spherical Array Processing 

*** 
## Meeting 6 (26 Jan 18) 
### Content: 
1. First lecture on Beam Forming 
2. Introduction to array calibration process 
3. Set up of equipment 
4. Update on interfacing with RICOH THETA V camera
5. Realised that initial algorithm for frame detection wasn't robust in the lab  

### To Do: 
1. Attempt to interface RICOH THETA V with OpenCV Video Feed
2. Download and install drivers of Signal Processor for array calibration process

*** Meeting 7 (5 Feb 18) 
### Content: 
1. Update that RICOH Theta V cannot interface with OpenCV directly via LiveFeed 
2. Discussed update of frame detection algorithm to focus on canny edge detection instead of colour masking - results were better 

### To Do: 
1. Find workaround for image processing stage