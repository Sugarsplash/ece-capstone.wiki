**Problem Identification**

Determining effective irrigation policies for agricultural practices can improve resource management and reduce costs. Irrigation scheduling can be complex and can vary greatly depending on many environmental factors. Currently, irrigation scheduling can be labor intensive to determine and execute. 

**Needs Assessment**

Irrigation policy needs to be determined and executed as inexpensively as possible.
In order to carry this out the device needs to:
- accept user configuration 
- determine irrigation needs
- actuate and measure irrigation flow 

**Customer Needs**
- Intuitive interface
- Autonomous irrigation of site




**Objective Statement**

Our device is intended to provide autonomous irrigation to a site selected by user. The user will need to install and configure the device. After the installation and configuration, the device will determine the irrigation needs of the site and determine irrigation schedule. The device will actuate irrigation flow to the site according to the irrigation needs. 
- Installation/Configuration:
The device will be placed in the irrigation site and will be connected to irrigation source. The device will then be supplied location, calendar date, desired watering time, and size of site to be irrigated via smartphone app.

- Determining irrigation needs:
The device will calculate extraterrestrial radiation using the current day and latitude. The device will collect daily high and low ambient air temperature. The device will calculate evapotranspiration in mm/day using extraterrestrial radiation and temperature data. The device will detect precipitation events and use this data along with evapotranspiration to determine irrigation schedule.

- Actuate irrigation:
The device will actuate and measure irrigation flow at the time specified by configuration until the calculated need is met.  

**Requirements**

**MUST**  
* Minimize inputs  
* Minimize program size  
* Determine irrigation policy  
* Not use soil moisture
* Acquire sensor data 
* Compute algorithm  
* Actuate flow     
* Measure flow rate  
* Do not activate flow during precipitation event
* Temperature must be sensed within a degree???
* Must know day of the year (real time clock)

**SHOULD**  
* Be effective in as varied environments as possible
* Be re-programmable while deployed  
* Wake up (every few hours?), pull (sample the data), sleep  
* Store sensor data
* Use BLE for communication
* Use a MPU comparable to the Atmel SAM3X(Arduino Due)
* Interact with users via smartphone app
* Battery life of at least 6 months

**MAY**  
* Push sensor and flow data to the cloud
* Auto configure device

**Functionality**

* The device will have a temperature sensor to record the ambient temperature throughout the day.
* The device will have a solenoid valve to deliver the water when activated.
* The device will have a flow sensor to help determine the amount of water being delivered.
* The device will have a rain drop sensor to check for precipitation events.

**Economic**

* The device will have a Cost of Ownership equal to the price of replacing a CR123A battery for the BL600 module.

**Energy**

* Power consumption TBD (both low and peak power consumption).
* The device will operate off of 1 CR123A battery and the solenoid valve will run off of a solid state relay in the area.
* For the instances when the solenoid doesn't have a relay with which to power itself, use another source that can provide at least 9 volts and up to 1 amp (needs at least 0.32 amps at 12 volts).

**Health & Safety**

* The device will be enclosed within a sealed, weather-resistant case. This enclosure should never be opened during raining periods when outside.

**Legal**

N/A

**Environmental**

* The device could potentially use rechargeable batteries, though the battery life of the regular battery is already quite long due the device's small power footprint.

**Maintainability**

* If the device ceases to function due to hardware failure, it will need to be replaced.

**Manufacturability**

* The device will use various passive components and the BL600 module.
* The device will have a sealed, weather-resistant case made of acrylic.

**Operational**

* The device will be intended for outdoor use when determining the algorithm for watering a field.
* The device could be used inside indoor areas such as a greenhouse.
* The device will be weather-resistant due to the acrylic casing. The device will not be drop resistant.

**Reliability & Availability**

* The device will be a prototype and will likely not become a commercial product (not for sale).
* The device will work as long as the battery has a charge and none of the hardware is damaged.

**Social & Culture**

* The device will have an Android app associated with it. This app will only be available in English.

**Political**

N/A

**Usability**

* The device will have a power switch to turn on the device.
* The device's associated Android app will display various types of data after activation (temperature low/high, precipitation event, etc.).

**Documentation**
* The device will have a document displaying how to initially turn it on and a description of how to download and use its associated Android app.