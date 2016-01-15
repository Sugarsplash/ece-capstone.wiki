    1) Algorithm  

**MUST**  
* Minimize inputs  
* Minimize program size  
* Determine irrigation policy  
* Not use soil moisture

**SHOULD**  
* Be effective in as varied environments as possible

**MAY**  
TBD



    2) Device 

**MUST**  
* Acquire sensor data 
* Compute algorithm  
* Actuate flow     
* Measure flow rate  
* Do not activate flow during precipitation event
* Temperature must be sensed within a degree???
* Must know day of the year (real time clock)


**SHOULD**  
* Be re-programmable while deployed  
* Wake up (every few hours?), pull (sample the data), sleep  
* Store sensor data
* Use BLE for communication
* Use a MPU comparable to the Atmel SAM3X(Arduino Due)
* Interact with users via smartphone app
* Battery life of at least 6months

**MAY**  
* Push sensor and flow data to the cloud
* Auto configure device

  

