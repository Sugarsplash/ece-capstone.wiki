**Brief introduction of project sponsor, Sandeep Jain**

- 20 years at Intel
- Currently in Internet of Things (IOT) group, System Architecture
- Working with edge devices
- First time doing a capstone project at PSU
- Role: Advisor for capstone team (can ask questions and receive guidance on technical problems)

**View of the project**

	General:
	- Use lowest cost components to demonstrate concept
	- Can't use traditional soil moisture sensors that pierce the ground. Use environmental sensors
	- Come up with an algorithm that uses these low cost sensors to predict the watering schedule 	for a farming field
	- Once a schedule is made, turn on water taps as needed

	CPU:
	- An Arduino based platform was suggested, needs optimizations later on as it's power hungry
	    - Arduino Due (32-bit MCU, 64 Kbits of SRAM, 512 KB data storage, C/C++ algorithms)

	Sensors:
	- Environmental sensors
	    - Temperature, humidity, pressure, etc.
	- A sensor module was brought up that contained temperature, humidity and wind speed

	Communication:
	- BLE (Bluetooth Low Energy)
	- Zigbee was another option, though BLE seems to be the way to go for now
	- A BLE module was brought up that contained an MCU and some memory

	Power:
	- 9-Volt batteries or AA based battery packs

	Scale:
	- One device is good enough for a school project
	- Could make multiple for testing at different sites

**Additional points brought up in discussion**

	- We should verify that the data we collect is acceptable
	- Data can be stored locally. May store data in cloud if time permits
	- Should focus on creating efficient algorithms
	- Create boundaries for project to limit the project's scope
	- Might want to do multiple prototypes so that feedback can be applied to any additional prototypes created after the first
	- Narrow down the requirements for the project soon
	- Need a project schedule after finalizing requirements
	- Look into specifications and plans sometime afterwards
	- PSU will provide lab space
	- Project should have milestones every 4-to-6 weeks
	- Should spend a fair amount of time on testing (several weeks, potentially a month or more)
	- Could create mock-up ideas before prototyping
	- Assume we have historical data and existing environmental variables
	- Can use time sampling to check on humidity changes for evaporation rates
	- Should research existing algorithms for humidity
	- Look at irrigation schedulers (Home Depot)
	- Look into Zimmerman and Hillman algorithms
	- Drip irrigation can be used as either an overhead broadcast irrigation system or an underground irrigation system

**Thoughts**

	How do we want to collect the data?
	What kind of algorithms are being made?
	How do we want to keep track of environmental variables?

	- Different scenarios
		1) An actual farming field
		2) Small garden at Intel site
		3) Home garden

	What conditions might come about from these scenarios? Indoor and Outdoor use? Is it raining? How often and how much? Is it otherwise typically a clear sunny day?

	What types of plants are being grown?

	- Might want to contact environmental specialists (Oregon State, Washington State, etc.)
	- Could look into $3 Cortex M0+