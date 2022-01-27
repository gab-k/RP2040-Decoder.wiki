Overview
-------------------------------------
The Software is structured as follows:
* Core0.c
  - DCC package detection & decoding
  - Programming mode (Modify and read CVs on programming track)
  - Function management
* Core1.c
  - PID motor controller
  - ADC measurements
* CV.h
  - Default configuration variables