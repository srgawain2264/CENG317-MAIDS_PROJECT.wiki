![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_projectheading.png)
 
ABSTRACT

Break-ins occur every 90 seconds in Canada. [1] According to the Canadian Centre for Justice Statistics, during a typical home/business invasion robbery, a weapon is present 62% of the time and victims sustain injuries in 50% of the cases. [2] According to research studies, homes and businesses with a monitored security system are 2.2 and 4.5 times less likely to be burglarized, respectively. The Meis Alarm Intrusion Detection System (MAIDS) project is built around the low cost, credit-card sized computer, the Raspberry Pi 4 platform; a Broadcom BCM2711 SoC with a 1.5 GHz 64-bit quad-core ARM Cortex-A72 processor, with 1MB shared L2 cache. MAIDS also incorporates a PIR-based (Passive Infrared) motion detector used to sense movement of people/animals by detecting changes in infrared radiation impinging upon it, which varies on the temperature/surface characteristics of the objects in front of the sensor, and converts incoming infrared radiation into an output voltage triggering a detection. Moreover, many security events are initiated by sound (i.e. gunshots, aggressive behavior, breaking glass, etc.), thus, a sound sensor was also included employing a microphone capable of determining noise levels between 3 kHz and 6 kHz frequencies and providing input to buffer, peak detector and an amplifier to process output voltage signal to the Raspberry Pi 4 which executes required processing. MAIDS can deliver home/business multi-channel intrusion alerts (email with picture, Android push notifications, phone call and SMS messaging) after detecting an authenticated intrusion. Moreover, it is an affordable and reliable, simple-interface system that is small and easily deployed in any space that provides a rapid-response and reliable multiple-channel intrusion alerts in real-time. Maids keeps your family and business safe!
 
TABLE OF CONTENTS

PROJECT SUMMARY	5
PROJECT BACKGROUND	5
PROJECT OBJECTIVES:	6
PROJECT DETAILS:	6
PROJECT KEY ACTIVITIES:	6
PROJECT BLOCK DIAGRAM:	7
PROJECT SCHEDULE: GANTT CHART	7
PROJECT MATERIALS LIST:	8
PROJECT BUDGET:	10
PROJECT CIRCUIT GPIO.BOARD PIN CONNECTIONS:	11
Motion Sensor	11
LED	11
Buzzer	11
Sound Sensor	11
Push Button	12
PROJECT BREADBOARD:	12
PROJECT SCHEMATICS:	13
PROJECT PCB BOARD:	13
PROJECT SOFTWARE TECHNIQUES AND TOOLS:	14
Debugging Tools	14
Software testing Method	14
Software Development Technique	14
Vision:	14
Development Roadmap:	15
Project Timeline:	15
Deliverables:	15
Revision and Focus:	15
PROJECT OUTPUTS ON GitHub:	15
GitHub Link:	16
Project Proposal:	16
Schedule: Gantt chart	16
Fritzing Circuit:	16
Breadboard Circuit:	16
Project Schematics:	16
PCB Board Design:	16
Protective Case Design:	16
Bracket Design:	16
Webcam Holder Design:	16
Python Code:	16
Text Intrusion Database:	16
Web Page Database View:	17
Software List:	17
Research References:	17
MAIDS Read-Me:	17
MAIDS Testing Video:	17
PHP/MySQL Based MAIDS Intrusion Log Database	17
PROJECT OUTCOMES:	17
Surveillance Capabilities	17
Multi-channel Alerts	17
Sound Sensing Unit	17
Motion Sensing Unit	17
Signal Processing Circuitry	17
Intrusion Alarm System	17
Visual Capabilities	18
EMI Resistance	18
Reliability of the device	18
Control Unit	18
Secure Mode (All-Safe Mode):	18
Strategic Placement of Components	18
Enclosure Protection	18
User Information	18
Web-based Intrusion Database Log	18

PROJECT HIGHLIGHTS:	18
1.	Setup GitHub Account: Display project work on GitHub.	18
2.	Proposal/Schedule:	18
3.	Circuit Design:	18
4.	Select/Order Parts:	18
5.	Write Code:	18
6.	Breadboard Build:	18
7.	Breadboard/Python Testing:	18
8.	PCB Board Design:	19
9.	Solder PCB Board:	19
10.	Test PCB:	19
11.	Setup IoT:	19
12.	Design Enclosure:	19
13.	Assemble Project:	19
14.	Setup LAMP Stack:	19
15.	PHP/MySQL web page:	19
16.	Demo:	19
17.	Presentation/Final Report:	19
PROJECT ISSUES/CHALLENGES:	19
1.	Sensitivity Adjustments:	19
2.	False Alarms:	19
3.	Overlapping Leads:	19
4.	Sensor Threshold:	19
PROJECT PROPOSED IMPROVEMENTS:	19
1.	Tamper Proof:	19
2.	Protective Covering:	19
3.	Power Supply/Batteries	19
4.	2-way calling:	19
5.	Remote Arming/Disarming:	19
6.	Away Mode:	19
7.	Central Monitoring:	19
8.	Keypad Authentication:	20
9.	Add-ons and Integrations:	20
PROJECT BEST PRACTICES:	20
a.	Optimal Placement:	20
b.	Optimal Angle:	20
c.	Minimum Height:	20
d.	Pet Proofing:	20
e.	Designated Surveillance Areas:	20
DECLARATION:	20
MAIDS APPENDIX 1: RASPBERRY PI 4 MODEL B GPIO PINOUT REFERENCE	21
MAIDS APPENDIX 2: SOFTWARE INSTALLATION GUIDE	22
Setup Raspberry Pi 4 with Raspbian OS	22
LAMP Installation	22
APPENDIX 3: DESIGN PROTOTYPE CIRCUIT	23
Using GPIO.BOARD Pins (Input and Output sources) (GPIO.BOARD)	23
APPENDIX 4: MAIDS COMPARISON OF PRODUCTS IN MARKET	25
APPENDIX 5: PROJECT REFERENCES	26
APPENDIX 6: DUAL COLOR LED DATASHEET	27
APPENDIX 7: BUZZER DATASHEET	33





 
 	
MAIDS FINAL REPORT
MEIS-Alert Intrusion Detection System
Designed/Implemented by: Claudio F. Meis
Student No.: N00674230 - Course: CENG317
Professor: Austin Tian
School: Humber College
Program: Computer Engineering Technology


PROJECT SUMMARY

The aim of the project was to build an affordable, reliable and simple self-monitoring home/business intruder detection system based on the Raspberry Pi 4 platform, motion (Passive Infrared Sensor) and sound sensors, and connected to the internet (IoT) to deliver home/business intrusion alerts via email (with intrusion picture), Android push notifications, phone call and SMS messaging after detecting an authenticated intrusion. The system was completed in the period between September 6, 2019 and October 30, 2019, delivering a human intrusion detection system using sound or infrared detection sensors with intrusion alerts delivered in real-time. 

PROJECT BACKGROUND

Break-ins occur every 90 seconds in Canada. [1] In 2015, statistics Canada showed that there were 159,338 burglaries across Canada and all types of properties. That is 444 reported burglaries per 100,000 persons. In other words, 4% of all Canadian households were burglarized; that is to say 1 out of 28 households were burglarized across the country. [2]
Close to home, in the City of Toronto, Statistics Canada reported that in 2018 there were 14,265 Break and entering cases reports; that is 227.36 reported burglaries per 100,000 persons, an increase of 3.81% from 2017. According to the report, 1,723 persons were charged with the offence; 145 youths between the ages of 12 and 17 years of age were charged. [3]
More disturbing, according to the Canadian Centre for Justice Statistics, a typical home/business invasion robbery in Canada is carried out by strangers 68% of the time in which a weapon is present 62% of the time (firearms 33%, Knives or cutting instruments 30% other weapons 42%) during the home/business invasion and victims sustain injuries in 50% of the cases. [4]
Taking into account the abovementioned statistics, it is not surprising that home/business owners are looking for a home intrusion detection system to safeguard their families and property. However, they are finding it more difficult to protect their families, homes and businesses with the skyrocketing pricing of commercial alarm systems. For example, Vivint will charge around $700 just for the basic starter equipment package and a monthly monitoring fee between $30 and $45 dollars per month on a 42 to 60 month contract; that is between $1300 and $2700 per year!
According to research studies, homes with a monitored security system are 2.2 times less likely to be burglarized, and business with a monitored security system are 4.5 times less likely to be burglarized. In addition, 85% of police chiefs recommend the installation of monitored security systems.

PROJECT OBJECTIVES:

MAIDS (Meis Intrusion Detection System) real-world project satisfies the following requirements:
1.	Provide an affordable (under $250) home or business intrusion detection system (IDS).
2.	Provide a small and easily deployed DYY IDS for any space.
3.	Provide the user with a simple IDS interface.
4.	Provide rapid-response and reliable multiple-channel intrusion alerts in real-time.
5.	Eliminate monthly monitoring fee (self-monitoring system).
6.	Provide database information for authorities use.
7.	No contract required.

PROJECT DETAILS:

1.	Name of Organization: 	        Humber College – Computer Engineering Technology
2.	Project Title: 			MAIDS - CENG317 Project
3.	Contact Person: 		Claudio F. Meis – N00674230
4.	Telephone: 			437-230-4874
5.	Email: 				cfpm@live.ca
6.	Report Preparation Date: 	October 30, 2019
7.	Project Start Date: 		September 6, 2019
8.	Actual Start Date: 		September 6, 2019
9.	Project End Date: 		October 30, 2019
10.	Actual End Date: 		October 30, 2019

PROJECT KEY ACTIVITIES:

1.	Project proposal.
2.	Project schedule, Gantt chart.
3.	Design the circuit and select the parts.
4.	Components ordered and ready to build the circuit.
5.	Design of your PCB board with Fritzing.
6.	Breadboard test of designed circuit.
7.	PCB board design.
8.	Design of the PCB must finish.
9.	Breadboard version of circuit must function.
10.	Solder the PCB board starts.
11.	PCB board testing should be completed.
12.	Data communication to the embedded CPU board should be set up.
13.	Enclosure design. 
14.	Enclosure due and project should be finished and assembled together. 
15.	Project demo.
16.	Individual presentations and the final report due.

PROJECT BLOCK DIAGRAM:
 

PROJECT SCHEDULE: GANTT CHART

 
PROJECT MATERIALS LIST:

Raspberry Pi running Raspbian
 	Raspberry Pi 4 Model B 2019 Quad Core 64 Bit WiFi Bluetooth (4GB)
	1.5GHz quad-core 64-bit ARM Cortex-A72 CPU 
	4GB of LPDDR4 SDRAM
	Full-throughput Gigabit Ethernet
	Dual-band 802.11ac wireless networking
	Bluetooth 5.0
	Two USB 3.0 and two USB 2.0 ports
	Dual monitor support, at resolutions up to 4KVideoCore VI graphics supporting OpenGL ES 3.x4Kp60 hardware decode of HEVC video

Sound Sensor
 	DAOKI 5PCS High Sensitivity Sound Microphone Sensor Detection Module For Arduino AVR PIC 
	Sensitivity adjustable
	 Working voltage: DC 4-6V
	Digital switch output (1 s and 0 s + v)
	Fixed bolt hole, convenient installation
	Size:34mm*16mm*15mm(length*width*height)

Passive Piezo Buzzer
 	GAOHOU 5V Passive Buzzer Piezo Speaker Play Song Melody Module for Arduino STM32
	Operating voltage: 3.3 - 5.2VDC
	Operating Current: 25mA (max)

PIR (Passive Infrared Sensor) 

 	Aukru 3X HC-SR501 Human Sensor Module Pyroelectric Infrared PIR  Sensor Detector 
	Product Type: HC--SR501 Body Sensor Module
	Operating voltage range: DC 4.5-20V
	Quiescent Current: <50uA 
	Trigger: L (Default repeated trigger)
	Delay time: 5-200S (adjustable) 
	Block time: 2.5S (default) 
	Board PCB Size:3.7x2.5x2cm (1.46x0.98x0.79inch)
	Angle Sensor: <100  cone angle
	Lens size sensor: Diameter: 23mm (Default)

Jumper Wires
 	Quimat 65pcs Assorted Length Multicolored Solderless Flexible Breadboard Jumper Cable Wires Male to Male for Arduino, Raspberry Pi Model A/Model B 1 1+ 2 3/Computer Module/Zero QY20

Copper Covered PCB Printed Circuit Board 
	Aexit 5 Pcs Copper Cover Single Side PCB Printed Circuit Board 10cm x 7cm
	Thickness (Approx.) : 1.5mm / 0.06";Material : FR-4, Copper Foil
	Product Name : PCB Board
	Size(Approx) : 10 x 7cm/ 3.9" x 2.76"(L*W)
	Color : Copper Tone
	Net Weight : 80g

Enable/Reset Alarm System Push Button

 	SunFounder Button Module for Arduino and Raspberry Pi
	Module Size: 12x12x5 mm size
	Working voltage: DC 5V
	Output digital signals;
	PCB size: 2.0 x 2.0 cm
	With power light and indicator of digital signal output

SunFounder Dual Color LED Sensor Module for Arduino and Raspberry Pi
 		Dual-color LED  capable of emitting light of two different colors (red and green).
	The LED is a common cathode one.
	PCB size: 2.0 x 2.0 cm
	3-Pin anti-reverse cable included
	Working voltage: 3-5V DC

Falken Design Acrylic Sheet 
 		WT2447-1-8/1212 Acrylic White Sheet, Translucent 55%, 12" X 12", 1/8" Thick
	Fabrication- ( easy to cut, drill, route and bend)
	Glossy and shiny surface
	Weatherproof and UV stable (for inside or outside projects)

Sandisk Extreme Pro 
 		32GB SDHC UHS-I Card (SDSDXXG-032G-GN4IN) [Newest Version]

Miscellaneous Items:		Solder Iron 40 Watt
	NR 211MP .035 inch. Flux-Cored Wire (10 lbs.)
	Prototyping Board
	Laser Printer
	Fritzing Software
	220 Ohm Resistor for LED
	4 Amp Power Adapter 
	Morris 70165 SPST Miniature Push Button
	M3 Nylon Hex Standoff Plastic Thread
	Mini Drill Black Portable Handheld Drill
	Conn Hdr 40pos 0.1 Tin Pcb 3.28000 3.28
	Conn Hdr 2pos 0.1 Gold Pcb 0.45200 4.52
	Conn Hdr 3pos 0.1 Gold Pcb 0.53000 1.59	

PROJECT BUDGET:

Item Description	No. of Units	Total Cost (CDN  $)
1	Raspberry Pi 4 Model B (2GB) Running Raspbian	1	65.95
2	Falken Design WT2447-1-8/1212 Acrylic White Sheet, Translucent 55%, 12" X 12", 1/8" Thick	1	13.78
3	Willwin 5pcs High Sensitivity Sound Microphone Sensor Detection Module For Arduino AVR PIC	5	11.98
4	Uxcell A14092500ux0825 DIY Project DC3-24V Continuous Sound Alarm Buzzer, Black, 2 Piece	1	7.24
5	Robojax Hc-Sr505 Pir (Passive Infrared) Motion Infrared Sensor Module	1	11.40
6	120pcs 20cm Length Jumper Wires/Dupont Cable Multicolored(10 Color) 40pin M To F, 40pin M To M, 40pin F To F For Breadboard/Arduino Based/DIY/Raspberry Pi 2 3/Robot Ribbon Cables Ki	1	9.99
7	Morris 70165 SPST Miniature Push Button, Maintained Contact, On-Off With 6" Leads, Black	1	12.24
8	Wifi Wireless Transceiver	1	17.00
9	Smraza Compatible With Raspberry Pi 4 Power Supply With ON/Off Switch, 5V 3A USB-C Charger Adapter For Raspberry Pi 4 Model B 1GB / 2GB / 4GB Version	1	13.59
10	M3 Nylon Hex Standoff Plastic Thread Motherboard Spacer Prototyping Accessories For PCB, Quadcopter Drone, Computer & Circuit Board Assortment Kit (M3 Male Female ; Black)	1	11.62
11	Sandisk Extreme Pro 32GB SDHC UHS-I Card (SDSDXXG-032G-GN4IN) [Newest Version]	1	19.20
12	MG Chemicals 500 Series Copper Clad Prototyping Board With 1-Ounce Copper, 1/32-Inch Copper Thick, 2 Side, 6-Inch Length X 4-Inch Width, FR4	1	10.32
13	Mini Drill Black Portable Handheld Drill Metal Hole Punch Machine Hand Tools For Ordinary Wood Plastic Acrylic Books Voucher Books	1	9.79
14	BB830 Solderless Breadboard - White	1	9.60
	Part: S6104-Nd
Mfg : Sullins Connector Solutions / Pptc202lfbn-Rc
Desc: Conn Hdr 40pos 0.1 Tin Pcb 3.28000 3.28
Coo : Taiwan Eccn: Ear99 Htsus: 8536.69.4040
Lead Free Rohs3 Comp Reach Unaffected Jan-2019	1	2.29
15	Part: S7035-Nd
Mfg : Sullins Connector Solutions / Pppc021lfbn-Rc
Desc: Conn Hdr 2pos 0.1 Gold Pcb 0.45200 4.52
Coo : Taiwan Eccn: Ear99 Htsus: 8536.69.4040
Lead Free Rohs3 Comp Reach Unaffected Jan-2019	8	4.52
16	Part: S7036-Nd
Mfg : Sullins Connector Solutions / Pppc031lfbn-Rc
Desc: Conn Hdr 3pos 0.1 Gold Pcb 0.53000 1.59
Coo : Taiwan Eccn: Ear99 Htsus: 8536.69.4040
Lead Free Rohs3 Comp Reach Unaffected Jan-2019	3	1.59
17	Part: S7002-Nd
Mfg : Sullins Connector Solutions / Pptc041lfbn-Rc
Desc: Conn Hdr 4pos 0.1 Tin Pcb 0.65000 1.30
Coo : Taiwan Eccn: Ear99 Htsus: 8536.69.4040
Lead Free Rohs3 Comp Reach Unaffected Jan-2019	4	1.38
TOTAL PROJECT COST	233.48

PROJECT CIRCUIT GPIO.BOARD PIN CONNECTIONS:

Raspberry Pi 4 Model B and Sensors Connections
Sensor	        Sensor Pin	RP4 Pin	Sensor Pin	RP4 Pin	Sensor Pin	RP4 Pin
Motion Sensor	VCC	        5V	MIDDLE PIN 	PIN 29	GND	        GND
LED 	        GREEN	        PIN 9	RED	        PIN 11	GND	        GND
Buzzer	        -VE PIN 	GND	+VE PIN 	PIN 33		
Sound Sensor	VCC	        5V	GND	        GND	D0	        PIN 31
Push Button	VCC	        5V	SIGNAL PIN 	PIN 7

Expected outcome:
The system should set off a visual and audible alarm whenever motion or sound is detected and engage the mailing system to send a time-stamped picture of the intruder to the home/business owner, as well as, an Android push notification, SMS message and phone call, while recording intrusion in mysql-php-based database.

PROJECT BREADBOARD:
 

PROJECT SCHEMATICS:

 
PROJECT PCB BOARD:

 
PROJECT SOFTWARE TECHNIQUES AND TOOLS:

Debugging Tools
Thonny as debugger
Mac OS X, Linux, Windows
•	Used for programming python code.
•	Chosen because of program runtime visualization.
•	Provided stepping both in statements and expressions
•	no-hassle variables view, separate mode for explaining references etc.
!PyCharm IDE
Mac OS X, Linux, Windows	
•	Integrated debugger.
•	Unit testing.
•	Conditional and Exception breakpoint types are available for more precise control. 
•	Debug console allows executing any Python statements in the context of the process being debugged while stopped at a breakpoint.
•	Code formatting

Software testing Method
Unit Testing	
Focused on smallest unit of software design.
Tested individual units from group of inter related units.
Used sample input and observed corresponding outputs.

Software Development Technique
Agile	Agile was chosen for the following reasons:
•	Continual software develop.
•	Easily incorporated changing requirements.
•	Concentrated on delivering working software frequently in shortest possible time.
•	Very close relationship between development accomplishments and business advantage creation.
•	Working software is the primary measurement of progress.
•	Agile processes promote development that is sustainable.
•	Focuses constant attention to technical excellence and good design.
•	Simplicity essential to maximize work.
•	Self-organization creates best designs.
•	Allowed for constant  tuning and adjustments.

Vision:
For: Homeowners and business owners 
Who: People wanting to protect their families and businesses.
The: MAIDS –Intrusion Detection System Alarm
That: Affordable IDS with multi-channel alerts
Unlike: main competitors such as: Vivint, ADT, Brinks.
Our Product: affordable, small, easily deployed with simple interface providing rapid multi-channel response with database intrusion log and no contract IDS.

Development Road map:
Date:
Name:
Goal:
Objectives
Features:
Outcomes:
	Project Timeline:
•	Project Start Date: 		September 6, 2019
•	Project End Date: 		November 11, 2019
•	Actual End Date: 		November 11, 2019

Deliverable:
•	Project proposal and Project schedule, Gantt chart.
•	Design MAIDS circuit and select parts.
•	Order components ordered.
•	Build and test Breadboard circuit.
•	Design of PCB board.
•	Solder PCB board parts.
•	Test PCB board.
•	Setup data communication (IoT).
•	Design enclosure. 
•	Assemble all components together
•	Present project, demo project and hand in final report.
	Revision and Focus:

PROJECT OUTPUTS ON GitHub:

GitHub Link:	https://github.com/srgawain2264/CENG317-MAIDS_PROJECT

Project Proposal:
Document Type: Word Document (.docx)
Link/File Name: MAIDS PROJECT PROPOSAL 2019.docx
Description: MAIDS Project Proposal
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Schedule: Gantt chart
Document Type: Word Document (.docx)
Link/File Name: MAIDS TENTATIVE PROJECT BUDGET2.docx
Description: MAIDS Project Budget
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Fritzing Circuit:
Document Type: Frtitzing (.fzz)
Link/File Name: MAIDS FINAL CIRCUITD DESIGN 12-10-2019.fzz
Description: Fritzing circuit design.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Breadboard Circuit:
Document Type: .pdf
Link/File Name: breadboard.pdf
Description: Breadboard Circuit Design.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Project Schematics:
Document Type: .pdf
Link/File Name: schematics.pdf
Description: MAIDS schematics Circuit Design.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

PCB Board Design:
Document Type: .pdf
Link/File Name: pcb board.pdf
Description: PCB Board Circuit Design.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Protective Case Design:
Document Type: .pdf, .cdr, .svg
Link/File Name: MAIDS CASE 5 FINAL a.pdf
Description: MAIDS Protective Enclosure.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Bracket Design:
Document Type: .skb, .stl, . dae
Link/File Name: Brackets
Description: Side/Corner Brackets.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Webcam Holder Design:
Document Type: .skb, .stl, . dae
Link/File Name: webcam_holder.skb
Description: Webcma Holder Bracket.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Python Code:
Document Type: Python (.py)
Link/File Name: maids_final_python_code_22102019.py
Description: MAIDS Python Code.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Text Intrusion Database:
Document Type: Text (.txt)
Link/File Name: maids_alarm_record.txt
Description: MAIDS Text-Based Database.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Web Page Database View:
Document Type: Web Page (.html)
Link/File Name: maidsintrusion.php
Description: MAIDS Web Page Database Log.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Software List:
Document Type: Text (.txt)
Link/File Name: Software
Description: MAIDS Software List.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

Research References:
Document Type: Text (.txt)
Link/File Name: maids research references.txt
Description: MAIDS Research References List
Metrics: Site: github.com Views: 1 Unique Visitors: 1

MAIDS Read-Me:
Document Type: .md
Link/File Name: README.md
Description: MAIDS Logo and Information File.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

MAIDS Testing Video:	Document Type: .mp4
Link/File Name: video-1571718405.mp4
Description: MAIDS Sound/Motion Test 1 video.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

PHP/MySQL Based MAIDS Intrusion Log Database	Document Type: .php
Link/File Name: insertmysql.php
Description: PHP.MySQL based web page database. 
Metrics: Site: github.com Views: 1 Unique Visitors: 1

PROJECT OUTCOMES:

Surveillance Capabilities
Motion and sound sensor devices within MAIDS cause the initiation of a local audible/visible alarm.

Multi-channel Alerts
Transmission of alarm alerts to home/business owner, police department or central monitoring station via email (with picture), Android Push Notifications, SMS Messaging and phone calls.

Sound Sensing Unit
A sound sensing device that has the ability to detect continuous attack noises in the audio frequency range up to 10 kHz.

Motion Sensing Unit
A motion sensing device that has the ability to detect distinguish between object movement and human movement, cover a motion cone of 110°, distance of up to 7 meters within operating temperature from -20° to +80° Celsius and low power consumption of 65mA.

Signal Processing Circuitry
Provides separate signal processing circuitry for independent sensing microphone and PIR motion sensor.

Intrusion Alarm System
Intended for use in intrusion alarm systems to provide premise-protection (home/business) of spaces and other secure areas

Visual Capabilities
The camera takes a photographic record of the event and intruder when the alarm is activated providing a caption containing time of entry, place of entry and address of home/business. Photographic/video record is included in email message to the owner and can help law enforcement track down potential criminals or trespassers.

EMI Resistance
A sound sensing device that will not enter the alarm state when subjected to moderate levels of radiated electromagnetic fields and conducted interference.

Reliability of the device
MAIDS performed reliably in 50 out of 54 trial runs.

Control Unit
Raspberry Pi 4, Python Code and Sound/Motion sensing devices that provides the electronic circuitry to process the signal from the sensor and initiate an alarm signal when attack noises are detected.

Secure Mode (All-Safe Mode)	
Sound/Motion sensing system where all sensors and control unit are active and ready to respond to attack sounds and motions.

Strategic Placement of Components
Electronic alarm sensors strategically placed so that they can monitor conditions that require security alerts.

Enclosure Protection	
Designed MAIDS case to protect equipment from damage.

User Information
	The following information items shall be among those supplied to the user by the manufacturer/distributor: 
1.	Full installation and operating instructions.
2.	The sound sensing frequency range (<10 kHz).
3.	The options incorporated into the device (multi-channel notifications).
4.	The power rating (65mA).
5.	The voltage rating (+5V).
6.	The temperature operative range (-20°- - +80°C).
7.	Maximum operational period under standby power.
8.	Certification of compliance with this standard.

Web-based Intrusion Database Log
Designed and implemented a web-based intrusion database log developed with PHP and MySQL.

PROJECT HIGHLIGHTS:

The most important aspects of the project are as follows:

1.	Setup GitHub Account: Display project work on GitHub.
2.	Proposal/Schedule: Project proposal and Project schedule.
3.	Circuit Design: Design the MAIDS circuit.
4.	Select/Order Parts: Select and order components for MAIDS.
5.	Write Code: Write motion/sound sensor Python code for project.
6.	Breadboard Build: Build breadboard circuit
7.	Breadboard/Python Testing: Python code/breadboard testing.
8.	PCB Board Design: Design PCB board with Fritzing.
9.	Solder PCB Board: Solder PCB Board components.
10.	Test PCB: Test PCB board.
11.	Setup IoT: Setup data communication to Raspberry Pi 4.
12.	Design Enclosure: Design MAIDS enclosure. 
13.	Assemble Project: Assemble all parts of MAIDS project. 
14.	Setup LAMP Stack: Setup LAMP stack to use web page access to MAIDS intrusion database log.
15.	PHP/MySQL web page: Save-to/display MySQL database intrusion log.
16.	Demo: Demo project.
17.	Presentation/Final Report: MAIDS class presentation and hand-in final MAIDS report

PROJECT ISSUES/CHALLENGES:

1.	Sensitivity Adjustments: Adjusting the sensitivity of the motion sensor can be tricky with sensor potentiometers.
2.	False Alarms: Improper installation of the device (common traffic area/improper heights) can lead to a false detection caused by the movement of objects such as pets, blinds, and curtains within the range of a motion detector.
3.	Overlapping Leads: PCB board design has to take into consideration short-circuits created between leads and placed in different layers.
4.	Sensor Threshold: Adjusting the sensor’s threshold of allowed movement so that small movements in the room from events such as blind movement do not constantly set the alarm system off.

PROJECT PROPOSED IMPROVEMENTS:

1.	Tamper Proof: Provide some type of alert if the alarm device has been tampered with or opened.
2.	Protective Covering: Provide protective covering for surface-mounted contact switches, wire connections, and wire distributions. These protective coverings must be strong enough to withstand damage due to collisions and bumps.
3.	Power Supply/Batteries: Alarm sensors need a power supply that cannot be interrupted. Backups and/or batteries will be required.
4.	2-way calling: configured to allow two-way calling with your alarm company. This will allow you to speak to your security system provider without picking up the phone.
5.	Remote Arming/Disarming: Remote arming/disarming IoT circuit.
6.	Away Mode: Provide and automatic Away Mode - the system assumes that you are out of the house, and will therefore enable all sensors between certain daily hours.
7.	Central Monitoring: Provide a central monitoring station connected to the home/business security system for action in times of emergency. 
8.	Keypad Authentication: Addition of a keypad for authentication, arming/disarming of MAIDS.
9.	Add-ons and Integrations: Allow users to create custom zones using a combination of sensors and cameras.

PROJECT BEST PRACTICES:

a.	Optimal Placement: The optimal place to install MAIDS is in a corner, so the 90 degrees of coverage run along each wall, effectively covering the maximum amount of space.
b.	Optimal Angle: Motion detectors take a longer time to react to someone walking in a straight line directly towards the motion detector’s lens, therefore, motion detectors are best suited to detecting movement made across the room, parallel to the lens.
c.	Minimum Height: Install motion sensors at a height between 7 and 8 feet above the ground pointing downwards at an angle to cover the room.
d.	Pet Proofing: Pet-proof motion detectors require a minimum of six feet between the motion detector and the animal to be effective so base your height placement on the height of your cat/dog at his tallest point when standing or jumping, depending on temperament.
e.	Designated Surveillance Areas: Confine pets to areas that are not covered by your motion sensors while you are away.

DECLARATION:

I declare that the information provided in this final report is true and accurate to the best of my knowledge. 

Name: Claudio F. Meis
Date: November 11, 2019
 
MAIDS APPENDIX 1: RASPBERRY PI 4 MODEL B GPIO PINOUT REFERENCE

Wedge Silk	Python (BCM)	WiringPi GPIO	Name	P1 Pin Number	Name	WiringPi GPIO	Python (BCM)	Wedge Silk
			3.3v DC Power	1	2	5v DC Power			
SDA		8	GPIO02 (SDA1, I2C)	3	4	5v DC Power			
SCL		9	GPIO03 (SCL1, I2C)	5	6	Ground			
G4	4	7	GPIO04 (GPIO_GCLK)	7	8	GPIO14 (TXD0)	15		TXO
			Ground	9	10	GPIO15 (RXD0)	16		RXI
G17	17	0	GPIO17 (GPIO_GEN0)	11	12	GPIO18 (GPIO_GEN1)	1	18	G18
G27	27	2	GPIO27 (GPIO_GEN2)	13	14	Ground			
G22	22	3	GPIO22 (GPIO_GEN3)	15	16	GPIO23 (GPIO_GEN4)	4	23	G23
			3.3v DC Power	17	18	GPIO24 (GPIO_GEN5)	5	24	G24
MOSI		12	GPIO10 (SPI_MOSI)	19	20	Ground			
MISO		13	GPIO09 (SPI_MISO)	21	22	GPIO25 (GPIO_GEN6)	6	25	G25
CLK		(no worky 14)	GPIO11 (SPI_CLK)	23	24	GPIO08 (SPI_CE0_N)	10		CD0
			Ground	25	26	GPIO07 (SPI_CE1_N)	11		CE1
IDSD		30	ID_SD (I2C ID EEPROM)	27	28	ID_SC (I2C ID EEPROM)	31		IDSC
G05	5	21	GPIO05	29	30	Ground			
G6	6	22	GPIO06	31	32	GPIO12	26	12	G12
G13	13	23	GPIO13	33	34	Ground			
G19	19	24	GPIO19	35	36	GPIO16	27	16	G16
G26	26	25	GPIO26	37	38	GPIO20	28	20	G20
			Ground	39	40	GPIO21	29	21	G21
![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/SCHEMATICS%20AND%20PCB%20BOARD/raspberry4-GPIO.png)
 
MAIDS APPENDIX 2: SOFTWARE INSTALLATION GUIDE
Setup Raspberry Pi 4 with Raspbian OS 
Download Raspbian for Raspberry Pi 4:	http://www.raspberrypi.org/downloads/

Software to write Raspbian to SD card:  	https://www.raspberrypi.org/documentation/installation/installing-images/
Install compiler	$ sudo apt-get install build-essential
Install required packages	$ sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
Install optional packages	$ sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
LAMP Installation
	
APPENDIX 3: DESIGN PROTOTYPE CIRCUIT 
Using GPIO.BOARD Pins (Input and Output sources) (GPIO.BOARD)
PIR Sensor/Raspberry Pi 4 Connections
PIR Sensor	Raspberry Pi 4
VCC	5V
Middle Pin (input)	GPIO pin 4
GND	GND
PIR Sensor Adjustments
	Orange screws are two potentiometers.
o	First Potentiometer: adjusts sensitivity of sensor
o	Second Potentiometer: adjusts amount of time sensor sends signal to Raspberry Pi 4.
	Adjust potentiometers as needed.
	
LED Connections/Raspberry Pi 4 Connections
LED	Raspberry Pi 4
Short end of LED	GND
Red LED	GPIO pin 13
Green LED	GPIO pin 13
	
Buzzer Connections/Raspberry Pi 4 Connections
Buzzer	Raspberry Pi 4
-ve pin on buzzer 	GND
+ve pin on buzzer	GPIO pin 8

Sound Sensor Connections/Raspberry Pi 4 Connections
Sound Sensor	Raspberry Pi 4
VCC 	5V
GND	GND
Digital Output D0	GPIO pin 7

Alarm Reset Connections/Raspberry Pi 4 Connections
Push Button	Raspeberry Pi 4
VCC	5V
Signal Pin (input)	GPIO pin 10
GND	GND

Pi Camera/Raspberry Pi 4 Connections
Pi Camera	Raspberry Pi 4
USB Camera module 	USB port
	
Expected outcome:

The system should set off a visual and audible alarm whenever motion or sound is detected and engage the mailing system to send a time-stamped picture of the intruder to the home/business owner.

 
APPENDIX 4: MAIDS COMPARISON OF PRODUCTS IN MARKET

The top five home/business security system in Canada similar to MEIS-Alert are:
Provider	Monitoring Price	Installation Type	Smart Home Integrations	Pros	Cons
Vivint	$29.99–$44.99/mo.	Professional	Yes	•	Top-notch equipment and detectors
•	Home automation integrations
•	Mobile control	•	Pricey equipment
•	Camera support only on $44.99 per month plan
ADT	$33.99–$53.99/mo.	Professional	Yes	•	Reliable monitoring
•	Wide availability	•	Pricey monitoring plans
•	No camera support
•	Mobile control on premium plan
Frontpoint	$34.99–$49.99/mo.	DIY	Yes	•	Easy installation process
•	Excellent customer support
•	Low equipment cost	•	3-year contract required
•	Camera and phone access only on Ultimate Plan
Brinks
$29–$39/mo.	DIY	Yes	•	Multi-channel security alerts
•	Fast response times	•	3-year contract required
•	Camera and phone access only on Home Complete with Video Plan
Ring Alarm	$5–$15/mo.	DIY	Yes	•	Affordable equipment
•	Low-priced professional monitoring
•	Camera and phone access on all plans	•	No Google Assistant support
5] – [7] Multiple references.

 
APPENDIX 5: PROJECT REFERENCES
 [1] King, Romana. 2011. The secret to stopping break-ins. MoneySence Magazine. Retrieved from https://www.moneysense.ca/spend/real-estate/the-secret-to-stopping-break-ins/, September 2019.

[2]Woodall, Mindy. 2019. Canadian Crime Rates Burglary & Home Invasion: A Real Threat. SecureHouse.ca. Retrieved from http://www.securehouse.ca/canadian-crime-rates-burglary-home-invasion-toronto.html, September 2019.

[3] Statistics Canada.  Table  35-10-0177-01   Incident-based crime statistics, by detailed violations, Canada, provinces, territories and Census Metropolitan Areas. Retrieved from https://doi.org/10.25318/3510017701-eng, September 2019.

[4] Breaking and Entering in Canada - 2002" survey conducted by Juristat - Canadian Centre for Justice Statistics, Statistics Canada. Retrieved from http://www.publications.gc.ca/site/archivee-archived.html?url=http://www.publications.gc.ca/Collection-R/Statcan/85-002-XIE/0050485-002-XIE.pdf, September 2019.

[5] Canadian Living, “Home Security: 10 Ways to Protect Your Home from Intruders”. Retrieved from https://www.canadianliving.com/home-and-garden/organization-and-cleaning/article/home-security-10-ways-to-protect-your-home-from-intruders?kbid=117104, September 2019.

[6] The Monitoring Association, “TMA Five Diamond Monitoring Centers”. Retrieved from https://tma.us/five-diamond-monitoring-centers/?kbid=117104, September 2019.

[7] Brinks, “Faster response with ASAPer”. Retrieved from https://help.brinkshome.com/hc/en-us/articles/360006895212-Faster-response-with-ASAPer?kbid=117104, September 2019.

[8] Additive manufacturing — General Principles — Overview of process categories and feedstock". ISO/ASTM International Standard. 17296-2:2015(E). 2015.

APPENDIX 6: DUAL COLOR LED DATASHEET
Dual-Color LED
Introduction
A dual-color light emitting diode (LED) is capable of emitting two different colors of light, typically red and green, rather than only one color. It is housed in a 3mm or 5mm epoxy package. It has 3 leads; common cathode or common anode is available. A dual-color LED features two LED terminals, or pins, arranged in the circuit in anti-parallel and connected by a cathode/anode. Positive voltage can be directed towards one of the LED terminals, causing that terminal to emit light of the corresponding color; when the direction of the voltage is reversed, the light of the other color is emitted. In a dual-color LED, only one of the pins can receive voltage at a time. As a result, this type of LED frequently functions as indicator lights for a variety of devices, including televisions, digital cameras, and remote controls.

Components
- 1 * Raspberry Pi
- 1 * Breadboard
- 1 * Network cable (or USB wireless network adapter)
- 1 * Dual-color LED module
- 1 * 3-pin anti-reverse cable

Experimental Principle
Connect pin R and G to GPIOs of Raspberry Pi, change the color of the LED from red to green by programming, and then use PWM to make it flash various mixed colors.
The schematic diagram:

Experimental Procedures
Step 1: Build the circuit

Raspberry Pi	Dual-Color LED Module
GPIO0	R
GND	GND
GPIO1	G
 
For C language users:
Step 2: Change directory
 cd /home/pi/SunFounder_SensorKit_for_RPi2/C/01_dule_color_led/
Step 3: Compile
gcc dule_color_led.c –lwiringPi -lpthread
Step 4: Run
sudo ./a.out

For Python users:
Step 2: Change directory
cd /home/pi/SunFounder_SensorKit_for_RPi2/Python/
Step 3: Run
sudo python 01_dule_color_led.py

Now you can see the dual-color LED changes from red to green alternately, as well as flashing a mixed color during the alternation.
  
C Code

#include <wiringPi.h>
#include <softPwm.h>
#include <stdio.h>

#define uchar unsigned char

#define LedPinRed    0
#define LedPinGreen  1

void ledInit(void)
{
	softPwmCreate(LedPinRed,  0, 100);
	softPwmCreate(LedPinGreen,0, 100);
}

void ledColorSet(uchar r_val, uchar g_val)
{
	softPwmWrite(LedPinRed,   r_val);
	softPwmWrite(LedPinGreen, g_val);
}

int main(void)
{
	int i;

	if(wiringPiSetup() == -1){ //when initialize wiring failed,print messageto screen
		printf("setup wiringPi failed !");
		return 1; 
	}
	//printf("linker LedPin : GPIO %d(wiringPi pin)\n",LedPin); //when initialize wiring successfully,print message to screen

	ledInit();

	while(1){
		ledColorSet(0xff,0x00);   //red	
		delay(500);
		ledColorSet(0x00,0xff);   //green
		delay(500);
		ledColorSet(0xff,0x45);	
		delay(500);
		ledColorSet(0xff,0xff);	
		delay(500);
		ledColorSet(0x7c,0xfc);	
		delay(500);
	}

	return 0;
}


Python Code

#!/usr/bin/env python
import RPi.GPIO as GPIO
import time

colors = [0xFF00, 0x00FF, 0x0FF0, 0xF00F]
pins = (11, 12)  # pins is a dict

GPIO.setmode(GPIO.BOARD)       # Numbers GPIOs by physical location
GPIO.setup(pins, GPIO.OUT)   # Set pins' mode is output
GPIO.output(pins, GPIO.LOW)  # Set pins to LOW(0V) to off led

p_R = GPIO.PWM(pins[0], 2000)  # set Frequece to 2KHz
p_G = GPIO.PWM(pins[1], 2000)

p_R.start(0)      # Initial duty Cycle = 0(leds off)
p_G.start(0)

def map(x, in_min, in_max, out_min, out_max):
	return (x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min

def setColor(col):   # For example : col = 0x1122
	R_val = col  >> 8
	G_val = col & 0x00FF
	
	R_val = map(R_val, 0, 255, 0, 100)
	G_val = map(G_val, 0, 255, 0, 100)
	
	p_R.ChangeDutyCycle(R_val)     # Change duty cycle
	p_G.ChangeDutyCycle(G_val)

def loop():
	while True:
		for col in colors:
			setColor(col)
			time.sleep(0.5)

def destroy():
	p_R.stop()
	p_G.stop()
	GPIO.output(pins, GPIO.LOW)    # Turn off all leds
	GPIO.cleanup()

if __name__ == "__main__":
	try:
		loop()
	except KeyboardInterrupt:
		destroy()

Copyright © 2012 - 2016 SunFounder. All Rights Reserved.

APPENDIX 7: BUZZER DATASHEET

Introduction
Buzzers can be categorized as active buzzers and passive ones (See the following picture).
  
Components
- 1 * SunFounder Uno board
- 1 * USB data cable
- 1 * Buzzer module
- Several jumper wires

Experimental Principle
Place the pins of two buzzers face up and you can see the one with a green circuit board is a passive buzzer, while the other with a black tape, instead of a board, is an active buzzer, as shown below.
  
An active buzzer has a built-in oscillating source, so it will make sounds when electrified. But a passive buzzer does not have such source, so it will not beep if DC signals are used; instead, you need to use square waves whose frequency is between 2K and 5K to drive it. The active buzzer is often more expensive than the passive one because of multiple built-in oscillating circuits.

Experimental Procedures
Passive Buzzer
Step 1: Build the circuit
                      Passive Buzzer Module              SunFounder Uno
                                 S ------------------------------------- D11
                                 - ------------------------------------ GND
                                 + -------------------------------------- 5V
Step 2: Program (Please refer to the example code in LEARN -> Get Tutorial on our website)
Step 3: Compile
Step 4: Upload the sketch to SunFounder Uno

Now, you can hear the passive buzzer beep for warning.
 
Active Buzzer
 
Note: The active buzzer has built-in oscillating source, so it will beep as long as it is electrified, but it can only beep with a fixed frequency.
 
Step 1: Build the circuit
 
                             Active Buzzer Module             SunFounder Uno
 
                                          S ------------------------------------ D1
 
                                          - ----------------------------------- GND
 
                                          + ------------------------------------ 5V
 
Step 2: Program (Please refer to the example code in LEARN -> Get Tutorial on our website)
 
Step 3: Compile
 
Step 4: Upload the sketch to SunFounder Uno
  
Now, you can hear the active buzzer beep.
 
Code for Passive
/*******************************************/
const int buzzerPin = 3;//the buzzer pin attach to
int fre;//set the variable to store the frequence value
/*******************************************/
void setup()
{
pinMode(buzzerPin,OUTPUT);
}
/*******************************************/
void loop()
{
for(int i = 200;i <= 800;i++) //frequence loop from 200 to 800
{
tone(3,i); //turn the buzzer on
delay(5); //wait for 5 milliseconds
}
delay(4000); //wait for 4 seconds on highest frequence
for(int i = 800;i >= 200;i--)//frequence loop from 800 downto 200
{
tone(3,i);
delay(10);
}
}

Code for Active
int buzzer = 11;//the pin of the active buzzer
void setup()
{
pinMode(buzzer,OUTPUT);//initialize the buzzer pin as an output
}
void loop()
{
unsigned char i,j;
while(1)
{
//output an frequency
for(i=0;i<80;i++)
{
digitalWrite(buzzer,HIGH);
delay(1);//wait for 1ms
digitalWrite(buzzer,LOW);
delay(1);//wait for 1ms
}
//output another frequency
for(i=0;i<100;i++)
{
digitalWrite(buzzer,HIGH);
delay(2);//wait for 2ms
digitalWrite(buzzer,LOW);
delay(2);//wait for 2ms
}
}
}

Copyright © 2012 - 2016 SunFounder. All Rights Reserved.

















