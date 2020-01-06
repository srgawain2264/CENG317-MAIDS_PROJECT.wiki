![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_projectheading.png)
 
# **ABSTRACT**

Break-ins occur every 90 seconds in Canada. [1] According to the Canadian Centre for Justice Statistics, during a typical home/business invasion robbery, a weapon is present 62% of the time and victims sustain injuries in 50% of the cases. [2] According to research studies, homes and businesses with a monitored security system are 2.2 and 4.5 times less likely to be burglarized, respectively. The Meis Alarm Intrusion Detection System (MAIDS) project is built around the low cost, credit-card sized computer, the Raspberry Pi 4 platform; a Broadcom BCM2711 SoC with a 1.5 GHz 64-bit quad-core ARM Cortex-A72 processor, with 1MB shared L2 cache. MAIDS also incorporates a PIR-based (Passive Infrared) motion detector used to sense movement of people/animals by detecting changes in infrared radiation impinging upon it, which varies on the temperature/surface characteristics of the objects in front of the sensor, and converts incoming infrared radiation into an output voltage triggering a detection. Moreover, many security events are initiated by sound (i.e. gunshots, aggressive behavior, breaking glass, etc.), thus, a sound sensor was also included employing a microphone capable of determining noise levels between 3 kHz and 6 kHz frequencies and providing input to buffer, peak detector and an amplifier to process output voltage signal to the Raspberry Pi 4 which executes required processing. MAIDS can deliver home/business multi-channel intrusion alerts (email with picture, Android push notifications, phone call and SMS messaging) after detecting an authenticated intrusion. Moreover, it is an affordable and reliable, simple-interface system that is small and easily deployed in any space that provides a rapid-response and reliable multiple-channel intrusion alerts in real-time. Maids keeps your family and business safe!
 
![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_tableofcontents1.png)
![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_tableofcontents2.png)


![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_projectheading.png)

# **PROJECT SUMMARY**

The aim of the project was to build an affordable, reliable and simple self-monitoring home/business intruder detection system based on the Raspberry Pi 4 platform, motion (Passive Infrared Sensor) and sound sensors, and connected to the internet (IoT) to deliver home/business intrusion alerts via email (with intrusion picture), Android push notifications, phone call and SMS messaging after detecting an authenticated intrusion. The system was completed in the period between September 6, 2019 and October 30, 2019, delivering a human intrusion detection system using sound or infrared detection sensors with intrusion alerts delivered in real-time. 

# **PROJECT BACKGROUND**

Break-ins occur every 90 seconds in Canada. [1] In 2015, statistics Canada showed that there were 159,338 burglaries across Canada and all types of properties. That is 444 reported burglaries per 100,000 persons. In other words, 4% of all Canadian households were burglarized; that is to say 1 out of 28 households were burglarized across the country. [2]

Close to home, in the City of Toronto, Statistics Canada reported that in 2018 there were 14,265 Break and entering cases reports; that is 227.36 reported burglaries per 100,000 persons, an increase of 3.81% from 2017. According to the report, 1,723 persons were charged with the offence; 145 youths between the ages of 12 and 17 years of age were charged. [3]

More disturbing, according to the Canadian Centre for Justice Statistics, a typical home/business invasion robbery in Canada is carried out by strangers 68% of the time in which a weapon is present 62% of the time (firearms 33%, Knives or cutting instruments 30% other weapons 42%) during the home/business invasion and victims sustain injuries in 50% of the cases. [4]

Taking into account the abovementioned statistics, it is not surprising that home/business owners are looking for a home intrusion detection system to safeguard their families and property. However, they are finding it more difficult to protect their families, homes and businesses with the skyrocketing pricing of commercial alarm systems. For example, Vivint will charge around $700 just for the basic starter equipment package and a monthly monitoring fee between $30 and $45 dollars per month on a 42 to 60 month contract; that is between $1300 and $2700 per year!

According to research studies, homes with a monitored security system are 2.2 times less likely to be burglarized, and business with a monitored security system are 4.5 times less likely to be burglarized. In addition, 85% of police chiefs recommend the installation of monitored security systems.

# **PROJECT OBJECTIVES**

MAIDS (Meis Intrusion Detection System) real-world project satisfies the following requirements:
1.	Provide an affordable (under $250) home or business intrusion detection system (IDS).
2.	Provide a small and easily deployed DYY IDS for any space.
3.	Provide the user with a simple IDS interface.
4.	Provide rapid-response and reliable multiple-channel intrusion alerts in real-time.
5.	Eliminate monthly monitoring fee (self-monitoring system).
6.	Provide database information for authorities use.
7.	No contract required.

# **PROJECT DETAILS**

* Name of Organization: 	Humber College – Computer Engineering Technology
* Project Title:                MAIDS - CENG317 Project
* Contact Person: 		Claudio F. Meis – N00674230
* Telephone: 			437-230-4874
* Email: 			cfpm@live.ca
* Report Preparation Date: 	October 30, 2019
* Project Start Date: 		September 6, 2019
* Actual Start Date: 		September 6, 2019
* Project End Date: 		October 30, 2019
* Actual End Date: 		October 30, 2019

# **PROJECT KEY ACTIVITIES**

* Project proposal.
* Project schedule, Gantt chart.
* Design the circuit and select the parts.
* Components ordered and ready to build the circuit.
* Design of your PCB board with Fritzing.
* Breadboard test of designed circuit.
* PCB board design.
* Design of the PCB must finish.
* Breadboard version of circuit must function.
* Solder the PCB board starts.
* PCB board testing should be completed.
* Data communication to the embedded CPU board should be set up.
* Enclosure design. 
* Enclosure due and project should be finished and assembled together. 
* Project demo.
* Individual presentations and the final report due.

# **PROJECT BLOCK DIAGRAM: HARDWARE/SOFTWARE**

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_blockdiagram2.png)

# **PROJECT HARDWARE/SOFTWARE INTERACTION DESCRIPTION**

In collaboration, MAIDS hardware and software work as follows:

* Pressing the rocking switch to the ON position will provide the power to the MAIDS system and generate a signal to the output GPIO pin on which the green colored LED is located and lighting it a green color.
* The main MAIDS software will run and generates a MAIDS welcoming screen with pertinent MAIDS system information for the user.
* Thereafter, the MAIDS system program will display the message: “MAIDS Surveillance Mode - Arming...” 
* Once system is armed, MAIDS warns the user by means of an audible message to clear the room and a countdown will commence (10 down to 1).
* Once the countdown is over, the program will display the message: “MAIDS Surveillance Mode - Armed and Active...”; at this point, MAIDS will be activated and actively surveilling the space around it.
* If motion or sound is detected by the motion (PIR) or sound sensors on the MAIDS PCB board, they will generate an input signal.
* The motion/sound input signal will travel by wires to the GPIO pins, setup with the BOARD numbering system, of the Raspberry Pi 4 Model B designated as inputs.
* The software will process the input signal on the particular input GPIO pin and provides the following response outputs:
* Audible messages are played stating that either motion or sound has been detected, that the intrusion is unlawful and that authorities are being notified.
* The green LED is then turned off and the red LED light turned ON, after which, the active buzzer is activated; both components will flash/buzz intermittently ON/OFF five times.
* Then, the following message is displayed: “Sending push notification to Android phone...” after which via the Internet the Pushover server is reached and made to originate a push notification to the user’s Android phone.
* Then, another message is displayed “Sending SMS notification to Android phone...”; again via the Internet, a Twilio (cloud communications platform as a service company) SMS server is reached and a SMS message is generated and sent to the user’s Android phone along with a confirmation message that is displayed on the screen (i.e. “Message sent ID: SM79c3534ddeb648ee898b7d4a0e76872f”)
* The software then displays the message “Sending Intrusion Alert to email...” and initiates the following sequence of events:
* i.	Logs into the user’s email server with the user’s username and password
* ii.	Runs a program named ‘fswebcam’ to take a picture of the intruder and adds intrusion information (time, place, address and alert message) onto the picture
* iii.	Then, generates the email with picture which is then sent, along with an intrusion alert message, to the user’s email.
* Immediately after the email is sent, the message “Appending Intrusion Alert to Database...” is displayed and the following takes place:
* A record of the intrusion stating intrusion id, time, place, person to contact, contact’s phone number and email is generated and saved onto the following databases:
* 1.	Text-based database
* 2.	MySQL database (entries accessible by browser)
* a.	Once the entry is placed in the database, the program displays the following message: “Record inserted successfully into MAIDS-DB; MySQL connection – CLOSED”
* At this point, the message “Calling Android phone...” is displayed and a phone called is placed to the user via Twilio server; a confirmation of the call made is displayed on the screen (i.e. “Phone call ID: CA3c525429de7a5145939b559285c96095”
* Finally, a siren audible is blasted through the connected speakers to frighten the intruder.

# **PROJECT SCHEDULE: GANTT CHART**

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_ganttchart.png)
 
# **PROJECT MATERIALS LIST**

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_raspi4.png)

## **Raspberry Pi 4 running Raspbian**

* Raspberry Pi 4 Model B 2019 Quad Core 64 Bit WiFi Bluetooth (4GB)
* 1.5GHz quad-core 64-bit ARM Cortex-A72 CPU 
* 4GB of LPDDR4 SDRAM
* Full-throughput Gigabit Ethernet
* Dual-band 802.11ac wireless networking
* Bluetooth 5.0
* Two USB 3.0 and two USB 2.0 ports
* Dual monitor support, @ RES. up to 4K, VideoCore VI graphics supporting OpenGL ES 3.x4Kp60 hardware decode HEVC 

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_soundsensor.png)

## **Sound Sensor**

* DAOKI 5PCS High Sensitivity Sound Microphone Sensor Detection Module For Arduino AVR PIC 
* Sensitivity adjustable
* Working voltage: DC 4-6V
* Digital switch output (1 s and 0 s + v)
* Fixed bolt hole, convenient installation
* Size:34mm*16mm*15mm(length*width*height)

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_buzzer.png)

## **Active Piezzo Buzzer**

* GAOHOU 5V Passive Buzzer Piezo Speaker Play Song Melody Module for Arduino STM32
* Operating voltage: 3.3 - 5.2VDC
* Operating Current: 25mA (max)

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_motionsensor.png)

## **Motion Sensor (PIR)**

* Aukru 3X HC-SR501 Human Sensor Module Pyroelectric Infrared PIR  Sensor Detector 
* Product Type: HC--SR501 Body Sensor Module
* Operating voltage range: DC 4.5-20V
* Quiescent Current: <50uA 
* Trigger: L (Default repeated trigger)
* Delay time: 5-200S (adjustable) 
* Block time: 2.5S (default) 
* Board PCB Size:3.7x2.5x2cm (1.46x0.98x0.79inch)
* Angle Sensor: <100  cone angle
* Lens size sensor: Diameter: 23mm (Default)

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_jumpwires.png)

## **Jumper Wires**

* Quimat 65pcs Assorted Length Multicolored Solderless Flexible Breadboard Jumper Cable Wires Male to Male for Arduino, Raspberry Pi Model A/Model B 1 1+ 2 3/Computer Module/Zero QY20

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_pcbboard.png)

## **Copper PCB Board**

* Aexit 5 Pcs Copper Cover Single Side PCB Printed Circuit Board 10cm x 7cm
* Thickness (Approx.) : 1.5mm / 0.06";Material : FR-4, Copper Foil
* Product Name : PCB Board
* Size(Approx) : 10 x 7cm/ 3.9" x 2.76"(L*W)
* Color : Copper Tone
* Net Weight : 80g

## **Push Button**

* SunFounder Button Module for Arduino and Raspberry Pi
* Module Size: 12x12x5 mm size
* Working voltage: DC 5V
* Output digital signals;
* PCB size: 2.0 x 2.0 cm
* With power light and indicator of digital signal output

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_ledmodule.png)

## **Dual Color LED Module**

* Dual-color LED  capable of emitting light of two different colors (red and green).
* The LED is a common cathode one.
* PCB size: 2.0 x 2.0 cm
* 3-Pin anti-reverse cable included
* Working voltage: 3-5V DC

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_acrylicsheets.png)

## **Acrylic Sheets**

* MT2447-1-8/1212 Acrylic White Sheet, Translucent 55%, 12" X 12", 1/8" Thick
* Fabrication- ( easy to cut, drill, route and bend)
* Glossy and shiny surface
* Weatherproof and UV stable (for inside or outside projects)

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_sdhc32gbcard.png)

## **SDHC 32 GB Storage Card**

* 32GB SDHC UHS-I Card (SDSDXXG-032G-GN4IN) [Newest Version]

## **Miscellaneous Items**

* Solder Iron 40 Watt
* NR 211MP .035 inch. Flux-Cored Wire (10 lbs.)
* Prototyping Board
* Laser Printer
* Fritzing Software
* 220 Ohm Resistor for LED
* 4 Amp Power Adapter 
* Morris 70165 SPST Miniature Push Button
* M3 Nylon Hex Standoff Plastic Thread
* Mini Drill Black Portable Handheld Drill
* Conn Hdr 40pos 0.1 Tin Pcb 3.28000 3.28
* Conn Hdr 2pos 0.1 Gold Pcb 0.45200 4.52
* Conn Hdr 3pos 0.1 Gold Pcb 0.53000 1.59	

# **PROJECT BUDGET**

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_budget1a.png)

# **CPU BOARD/SENSORS SELECTION CRITERIA AND FUNCTIONS**

## **CPU BOARD**
The Raspberry Pi is an affordable ($65 CAD) ARM based credit card sized (3.4 x 2.2 x 0.4 inches weighing 46 grams (1.62 ounces)) SBC (Single Board Computer) created by Raspberry Pi Foundation. Raspberry Pi runs Debian based GNU/Linux operating system Raspbian and ports of many other OSes exist for this SBC.
The Raspberry Pi 4 Model B 2019 was chosen because of the following characteristics:

* Low cost, low power consumption, fast &  powerful (Broadcom BCM2711B0 1.5GHz quad-core 64-bit ARM Cortex-A72 CPU) 
* Small form factor and weight to fit any space and transport.
* Two USB 3.0 and two USB 2.0 ports for additional component expandability
*  PoE capable for remote ON/OFF control 
* Ports:  Camera Serial Interface (CSI), Display Serial Interface (DSI) 
* 40-pin GPIO header providing two rows of I/O pins to directly access board for connecting external devices (switches, sensors, LEDs, etc.)
* Wireless networking: Dual-band 802.11ac Wi-Fi to connect anywhere
* Ethernet capable: communication with Twilio for Phone and SMS alerts
* Bluetooth capable: integration of speakers for instruction/warning audible

## **PIR SENSOR**

PIR devices is used to detect a person moving in/out of the detection zone with high reliability. Positive/negative thermal radiation change in contrast to a background, focused by the Fresnel lens, triggers the sensor element. Internally, the PIR detector contains a pyroelectric sensor made from pyroelectric materials, such as tri-glycine sulphate (TGS) or lithium tantalite, which change polarity when the temperature of the material changes due to thermal radiation). The sensor produces an electrical output signal when the temperature of the incident radiation changes. 

The PIR was chosen because of the following characteristics:

* Small rectangular board, inexpensive, low-power and easy to use
* Digital output pulse high (5V) when triggered (motion detected) and digital low when idle (no motion detected)
* Sensitivity range between 7-20 feet (3-6 meters)
* Detection angle approximately 120°
* Operating power 5V-12V DC input voltages

## **SOUND SENSOR**

Security events are initiated due to some sort of sound which includes gunshots, aggressive behavior, breaking the glass. The sound sensor uses a microphone which detects a sound. In essence, the sound sensor module is used to detect the intensity of sound employing a microphone to provide input to a buffer, a peak detector and an amplifier. The sound sensor is akin to the human ear; working on the same principles: a diaphragm (microphone) that captures the sound vibrations and changes them into signals (voltages). The microphone is essentially a magnet around which a metal wire is wound. When a sound signal hits the microphone the magnet within the senor vibrates and a voltage is produced in the coils. Then, processes an output voltage signal to a microcontroller. The sensor is capable of determining noise levels within DB’s or decibels at 3 kHz 6 kHz frequencies. Physically, the sound sensor includes three pins: Ground (GND), VCC (5V or 3.3V DC) and a digital signal output (DO). 

The sound sensor was chosen because of the following characteristics:

* An operating range between 3.3 V DC to 5.0 V DC
* An operating current between 4-5 mA
* A voltage gain of about 26 dB
* Impedance of 2.2k Ohms
* Frequency range between 16 to 20 kHz
* And a noise to signal ratio of 54 dB.
* Output model: digital switch outputs (0 and 1, high or low level)
* PCB size: 3.4cm * 1.6cm

# **PROJECT CIRCUIT GPIO.BOARD PIN CONNECTIONS:**

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_pinconnections.png)

# **PROJECT BREADBOARD**

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_breadboard.png)

# **PROJECT SCHEMATICS**

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_schematics2.png)
 
# **PROJECT PCB BOARD**

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_pcbboard2.png)

# **PCB DESIGN AND TESTING PROCEDURES**

The PCB board was designed using Fritzing software. Fritzing's PCB View lets you design and export layout files for single and double-sided, DIY Printed Circuit Boards which can be exported as Gerber files and then sent the Humber College Prototyping Lab resulting in a professional quality PCB manufacturing board. The MAIDS project was based on a two-layer design. The design separated the inputs and outputs layer from the ground layer with the I/O layer located at on the top surface of the PCB board while the ground layer was placed on the bottom layer.
The testing phase of the PCB board included the following: 
* Applying the CRC rules in Fritzing to identify possible trace overlaps that might lead to short circuits which were corrected as before passing on to the manufacturing process.
* Once manufactured, the board was meticulously inspected visually for board discolorations, broken traces, correct connections and cracks on the board itself. By examining the board and the surface-mounted components, one can identify obviously damaged or disconnected parts before beginning testing. In addition, the boards was inspected for obvious signs of oxidation and corrosion such as rust. Wires were also inspected to make sure all of the components were connected. PCB boards was found to be physically sound and correctly connected from node to node.
* A magnifying glass was used to identify tin whiskers between pads and solder joints along with tin bridges. None was found.
* No cracks or blobs of solder were found.
* Opens tests were performed with a multimeter to make sure currents flowed between nodes by means of a LED-Resistor component placed between connecting points (nodes) to check for electrical conductivity. All traces and vias were found to carry currents properly.
* Shorts-test were performed using a multimeter were the resistance between neighboring traces and pads were measured on a PCB resulting in high resistance. No shorts.

 ![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/images/maids_finalpcbboard.png)
 	 
# **ENCLOSURE DESIGN AND DESCRIPTION**

The enclosure was designed using CorelDraw 2018 for precise laser cutting. CorelDraw 2018 can export either .svg or .pdf files which are the preferred files for laser cutting. The document size should be a maximum of 12″ high by 24″ wide, always oriented in landscape ensuring that any artwork is constrained within the 12″x 24″ document size. The laser cutter uses vector lines to cut with the Stroke Width set to Hairline (0.000 mm wide). Outside laser cuts are colored green while inside cuts are colored red. Etching of words or logos requires any other color and lines thicker than 0.000 mm (hairline) which will result in the burning a light layer off of the top of the material. 

The enclosure for the MAIDS project used 3 mm thick white acrylic sheet as its base material. The design incorporated a small footprint, hollow-shell, 10 layer-stacked model designed for easy assembly and in order to reduce desktop footprint, provide boards protection as well as weight reduction. The case includes 4 aluminum heat sinks (CPU, memory, Ethernet and USB), a 30 mm x 30 mm fan for heat dissipation (connected to 5V and GND GPIO pins on board) and a cover. The physical characteristics of the enclosure are as follows: 85 mm (length) x 56 mm (width). The enclosure also accommodates holes for the C-Type power connector, 2 micro HDMI connectors, and an audio port, as well as holes for USB 3.0, USB 2.0 and Ethernet connectors. In addition, the enclosure incorporates holes for a display and a camera connector. Moreover, the enclosure integrates case icons clearly identifying available connectors (HDMI, USB, SD, Power Supply, etc,) ports. MAIDS project logo laser etched on each outward-facing surface of enclosure.

 
Figure 5: MAIDS project final enclosure design.
 	 	 
 	 	 
Figure 6: MAIDS Project final enclosure and internal component arrangement.


# **PROJECT SOFTWARE TECHNIQUES AND TOOLS**

## **Debugging Tools**

### **Thonny as debugger**
* Mac OS X, Linux, Windows
* Used for programming python code.
* Chosen because of program runtime visualization.
* Provided stepping both in statements and expressions
* no-hassle variables view, separate mode for explaining references etc.

### **PyCharm IDE**
* Mac OS X, Linux, Windows	
* Integrated debugger.
* Unit testing.
* Conditional and Exception breakpoint types are available for more precise control. 
* Debug console allows executing any Python statements in the context of the process being debugged while stopped at a breakpoint.
* Code formatting

## **Software testing Method**

### **Unit Testin**g	
* Focused on smallest unit of software design.
* Tested individual units from group of inter related units.
* Used sample input and observed corresponding outputs.

## **Software Development Technique**

### **Agile**
Agile was chosen for the following reasons:
* Continual software develop.
* Easily incorporated changing requirements.
* Concentrated on delivering working software frequently in shortest possible time.
* Very close relationship between development accomplishments and business advantage creation.
* Working software is the primary measurement of progress.
* Agile processes promote development that is sustainable.
* Focuses constant attention to technical excellence and good design.
* Simplicity essential to maximize work.
* Self-organization creates best designs.
* Allowed for constant  tuning and adjustments.

## **Vision**
* For: Homeowners and business owners 
* Who: People wanting to protect their families and businesses.
* What: MAIDS –Intrusion Detection System Alarm
* With: Affordable IDS with multi-channel alerts
* Unlike: main competitors such as: Vivint, ADT, Brinks.
* Our Product: affordable, small, easily deployed with simple interface providing rapid multi-channel response with database intrusion log and no contract IDS.

## **Deliverables**
* Project proposal and Project schedule, Gantt chart.
* Design MAIDS circuit and select parts.
* Order components ordered.
* Build and test Breadboard circuit.
* Design of PCB board.
* Solder PCB board parts.
* Test PCB board.
* Setup data communication (IoT).
* Design enclosure. 
* Assemble all components together
* Present project, demo project and hand in final report.

# **PROJECT OUTPUTS ON GitHub**

GitHub Link:	https://github.com/srgawain2264/CENG317-MAIDS_PROJECT

## **Project Proposal:**
Document Type: Word Document (.docx)
Link/File Name: MAIDS PROJECT PROPOSAL 2019.docx
Description: MAIDS Project Proposal
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Schedule: Gantt chart**
Document Type: Word Document (.docx)
Link/File Name: MAIDS TENTATIVE PROJECT BUDGET2.docx
Description: MAIDS Project Budget
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Fritzing Circuit:**
Document Type: Frtitzing (.fzz)
Link/File Name: MAIDS FINAL CIRCUITD DESIGN 12-10-2019.fzz
Description: Fritzing circuit design.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Breadboard Circuit:**
Document Type: .pdf
Link/File Name: breadboard.pdf
Description: Breadboard Circuit Design.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Project Schematics:**
Document Type: .pdf
Link/File Name: schematics.pdf
Description: MAIDS schematics Circuit Design.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **PCB Board Design:**
Document Type: .pdf
Link/File Name: pcb board.pdf
Description: PCB Board Circuit Design.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Protective Case Design:**
Document Type: .pdf, .cdr, .svg
Link/File Name: MAIDS CASE 5 FINAL a.pdf
Description: MAIDS Protective Enclosure.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Bracket Design:**
Document Type: .skb, .stl, . dae
Link/File Name: Brackets
Description: Side/Corner Brackets.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Webcam Holder Design:**
Document Type: .skb, .stl, . dae
Link/File Name: webcam_holder.skb
Description: Webcma Holder Bracket.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Python Code:**
Document Type: Python (.py)
Link/File Name: maids_final_python_code_22102019.py
Description: MAIDS Python Code.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Text Intrusion Database:**
Document Type: Text (.txt)
Link/File Name: maids_alarm_record.txt
Description: MAIDS Text-Based Database.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Web Page Database View:**
Document Type: Web Page (.html)
Link/File Name: maidsintrusion.php
Description: MAIDS Web Page Database Log.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Software List:**
Document Type: Text (.txt)
Link/File Name: Software
Description: MAIDS Software List.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **Research References:**
Document Type: Text (.txt)
Link/File Name: maids research references.txt
Description: MAIDS Research References List
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **MAIDS Read-Me:**
Document Type: .md
Link/File Name: README.md
Description: MAIDS Logo and Information File.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **MAIDS Testing Video:**	
Document Type: .mp4
Link/File Name: video-1571718405.mp4
Description: MAIDS Sound/Motion Test 1 video.
Metrics: Site: github.com Views: 1 Unique Visitors: 1

## **PHP/MySQL Based MAIDS Intrusion Log Database	**
Document Type: .php
Link/File Name: insertmysql.php
Description: PHP.MySQL based web page database. 
Metrics: Site: github.com Views: 1 Unique Visitors: 1

# **PROJECT OUTCOMES**

## **Surveillance Capabilities**
Motion and sound sensor devices within MAIDS cause the initiation of a local audible/visible alarm.

## **Multi-channel Alerts**
Transmission of alarm alerts to home/business owner, police department or central monitoring station via email (with picture), Android Push Notifications, SMS Messaging and phone calls.

## **Sound Sensing Unit**
A sound sensing device that has the ability to detect continuous attack noises in the audio frequency range up to 10 kHz.

## **Motion Sensing Unit**
A motion sensing device that has the ability to detect distinguish between object movement and human movement, cover a motion cone of 110°, distance of up to 7 meters within operating temperature from -20° to +80° Celsius and low power consumption of 65mA.

## **Signal Processing Circuitry**
Provides separate signal processing circuitry for independent sensing microphone and PIR motion sensor.

## **Intrusion Alarm System**
Intended for use in intrusion alarm systems to provide premise-protection (home/business) of spaces and other secure areas

## **Visual Capabilities**
The camera takes a photographic record of the event and intruder when the alarm is activated providing a caption containing time of entry, place of entry and address of home/business. Photographic/video record is included in email message to the owner and can help law enforcement track down potential criminals or trespassers.

## **EMI Resistance**
A sound sensing device that will not enter the alarm state when subjected to moderate levels of radiated electromagnetic fields and conducted interference.

## **Reliability of the device**
MAIDS performed reliably in 50 out of 54 trial runs.

## **Control Unit**
Raspberry Pi 4, Python Code and Sound/Motion sensing devices that provides the electronic circuitry to process the signal from the sensor and initiate an alarm signal when attack noises are detected.

## **Secure Mode (All-Safe Mode)**	
Sound/Motion sensing system where all sensors and control unit are active and ready to respond to attack sounds and motions.

## **Strategic Placement of Components**
Electronic alarm sensors strategically placed so that they can monitor conditions that require security alerts.

## **Enclosure Protection**	
Designed MAIDS case to protect equipment from damage.

## **User Information**

The following information items shall be among those supplied to the user by the manufacturer/distributor: 
* Full installation and operating instructions.
* The sound sensing frequency range (<10 kHz).
* The options incorporated into the device (multi-channel notifications).
* The power rating (65mA).
* The voltage rating (+5V).
* The temperature operative range (-20°- - +80°C).
* Maximum operational period under standby power.
* Certification of compliance with this standard.

## **Web-based Intrusion Database Log**
Designed and implemented a web-based intrusion database log developed with PHP and MySQL.

# **PROJECT HIGHLIGHTS**

The most important aspects of the project are as follows:

* Setup GitHub Account: Display project work on GitHub.
* Proposal/Schedule: Project proposal and Project schedule.
* Circuit Design: Design the MAIDS circuit.
* Select/Order Parts: Select and order components for MAIDS.
* Write Code: Write motion/sound sensor Python code for project.
* Breadboard Build: Build breadboard circuit
* Breadboard/Python Testing: Python code/breadboard testing.
* PCB Board Design: Design PCB board with Fritzing.
* Solder PCB Board: Solder PCB Board components.
* Test PCB: Test PCB board.
* Setup IoT: Setup data communication to Raspberry Pi 4.
* Design Enclosure: Design MAIDS enclosure. 
* Assemble Project: Assemble all parts of MAIDS project. 
* Setup LAMP Stack: Setup LAMP stack to use web page access to MAIDS intrusion database log.
* PHP/MySQL web page: Save-to/display MySQL database intrusion log.
* Demo: Demo project.
* Presentation/Final Report: MAIDS class presentation and hand-in final MAIDS report

# **PROJECT ISSUES/CHALLENGES**

* Sensitivity Adjustments: Adjusting the sensitivity of the motion sensor can be tricky with sensor potentiometers.
* False Alarms: Improper installation of the device (common traffic area/improper heights) can lead to a false detection caused by the movement of objects such as pets, blinds, and curtains within the range of a motion detector.
* Overlapping Leads: PCB board design has to take into consideration short-circuits created between leads and placed in different layers.
* Sensor Threshold: Adjusting the sensor’s threshold of allowed movement so that small movements in the room from events such as blind movement do not constantly set the alarm system off.

# **PROJECT PROPOSED IMPROVEMENTS**

* Tamper Proof: Provide some type of alert if the alarm device has been tampered with or opened.
* Protective Covering: Provide protective covering for surface-mounted contact switches, wire connections, and wire distributions. These protective coverings must be strong enough to withstand damage due to collisions and bumps.
* Power Supply/Batteries: Alarm sensors need a power supply that cannot be interrupted. Backups and/or batteries will be required.
* 2-way calling: configured to allow two-way calling with your alarm company. This will allow you to speak to your security system provider without picking up the phone.
* Remote Arming/Disarming: Remote arming/disarming IoT circuit.
* Away Mode: Provide and automatic Away Mode - the system assumes that you are out of the house, and will therefore enable all sensors between certain daily hours.
* Central Monitoring: Provide a central monitoring station connected to the home/business security system for action in times of emergency. 
* Keypad Authentication: Addition of a keypad for authentication, arming/disarming of MAIDS.
* Add-ons and Integrations: Allow users to create custom zones using a combination of sensors and cameras.

# **PROJECT BEST PRACTICES**

* Optimal Placement: The optimal place to install MAIDS is in a corner, so the 90 degrees of coverage run along each wall, effectively covering the maximum amount of space.
* Optimal Angle: Motion detectors take a longer time to react to someone walking in a straight line directly towards the motion detector’s lens, therefore, motion detectors are best suited to detecting movement made across the room, parallel to the lens.
* Minimum Height: Install motion sensors at a height between 7 and 8 feet above the ground pointing downwards at an angle to cover the room.
* Pet Proofing: Pet-proof motion detectors require a minimum of six feet between the motion detector and the animal to be effective so base your height placement on the height of your cat/dog at his tallest point when standing or jumping, depending on temperament.
* Designated Surveillance Areas: Confine pets to areas that are not covered by your motion sensors while you are away.

# **DECLARATION**

## **I declare that the information provided in this final report is true and accurate to the best of my knowledge. **

## **Name: Claudio F. Meis**
## **Date: November 11, 2019**

***


***

# **APPENDIX 1: RASPBERRY PI 4 MODEL B GPIO PINOUT REFERENCE**

![](https://github.com/srgawain2264/CENG317-MAIDS_PROJECT/blob/master/SCHEMATICS%20AND%20PCB%20BOARD/raspberry4-GPIO.png)

***

# **APPENDIX 2: SOFTWARE INSTALLATION GUIDE**

Setup Raspberry Pi 4 with Raspbian OS 
Download Raspbian for Raspberry Pi 4:	http://www.raspberrypi.org/downloads/

Software to write Raspbian to SD card:  	https://www.raspberrypi.org/documentation/installation/installing-images/
Install compiler	$ sudo apt-get install build-essential
Install required packages	$ sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
Install optional packages	$ sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
LAMP Installation


***

# **APPENDIX 3: DESIGN PROTOTYPE CIRCUIT **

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

 
***

# **APPENDIX 4: MAIDS COMPARISON OF PRODUCTS IN MARKET**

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


***

# **APPENDIX 5: PROJECT REFERENCES**
 [1] King, Romana. 2011. The secret to stopping break-ins. MoneySence Magazine. Retrieved from https://www.moneysense.ca/spend/real-estate/the-secret-to-stopping-break-ins/, September 2019.

[2]Woodall, Mindy. 2019. Canadian Crime Rates Burglary & Home Invasion: A Real Threat. SecureHouse.ca. Retrieved from http://www.securehouse.ca/canadian-crime-rates-burglary-home-invasion-toronto.html, September 2019.

[3] Statistics Canada.  Table  35-10-0177-01   Incident-based crime statistics, by detailed violations, Canada, provinces, territories and Census Metropolitan Areas. Retrieved from https://doi.org/10.25318/3510017701-eng, September 2019.

[4] Breaking and Entering in Canada - 2002" survey conducted by Juristat - Canadian Centre for Justice Statistics, Statistics Canada. Retrieved from http://www.publications.gc.ca/site/archivee-archived.html?url=http://www.publications.gc.ca/Collection-R/Statcan/85-002-XIE/0050485-002-XIE.pdf, September 2019.

[5] Canadian Living, “Home Security: 10 Ways to Protect Your Home from Intruders”. Retrieved from https://www.canadianliving.com/home-and-garden/organization-and-cleaning/article/home-security-10-ways-to-protect-your-home-from-intruders?kbid=117104, September 2019.

[6] The Monitoring Association, “TMA Five Diamond Monitoring Centers”. Retrieved from https://tma.us/five-diamond-monitoring-centers/?kbid=117104, September 2019.

[7] Brinks, “Faster response with ASAPer”. Retrieved from https://help.brinkshome.com/hc/en-us/articles/360006895212-Faster-response-with-ASAPer?kbid=117104, September 2019.

[8] Additive manufacturing — General Principles — Overview of process categories and feedstock". ISO/ASTM International Standard. 17296-2:2015(E). 2015.

***

# **APPENDIX 6: DUAL COLOR LED DATASHEET**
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

***

# **APPENDIX 7: BUZZER DATASHEET**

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


***
















