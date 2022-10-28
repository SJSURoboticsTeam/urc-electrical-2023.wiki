# Software
* All schematic and PCB designs will be done in EasyEDA (pro)
* Benefits:
   * Version control 
   * Team sharing 
   * Online editing

### **Version Control**
* We aim to have 2 - 3 revisions every year:
   * New revision: If you need to make any major changes after you have tested original PCB
   * Naming Convention: By Letter (Rev A, Rev B, Rev C, ...)
* Every time you make and edit on EasyEDA, you need to updatae the name and add description to account for the change 
   * Example when you start a revision, you will name it RevA.1. The next time you make a change, you need to name it RevA.2.

_Version Control Tutorial_
### Create New Version
Use: Project folder -> right click -> Version -> New Version

In the new version dialog, you type the version's name and description, and then create it. 
![image](https://user-images.githubusercontent.com/48102030/198442203-899d0ba6-2646-493b-8401-efef49433a22.png)

_Credits to [EasyEDA Tutorial](https://docs.easyeda.com/en/Introduction/Version-Control/index.html#Version-Management)_

### Common Keyboard Shortcuts
**Both**

**Shortcut**|**Function**
:-----:|:-----:
Space|Rotate selected objects
Right-Click|Keep right-click to pan canvas; Open offset dialog when select one object
A|Zoom In
Z|Zoom Out
D|Drag
K|Fit Window
R|Rotate selected objects
X|Flip Horizontal(doesn’t support footprint)
Y|Flip Vertical(doesn’t support footprint)
CTRL+X|Cut
CTRL+C|Copy
CTRL+V|Paste
CTRL+A|Select All
CTRL+Z|Undo
CTRL+Y|Redo
CTRL+S|Save
CTRL+F|Find Component
CTRL+D|Design Manager

**Schematic**

**Shortcut**|**Function**
:-----:|:-----:
W|Draw Wire
B|Draw Bus
U|Bus Entry
N|NetLabel
P|Place Pin
L|Draw Polyline
O|Draw Polygon
Q|Draw Bezier
C|Draw Arc
S|Draw Rect
E|Draw Ellipse
F|Freehand Draw
T|Place Text
I|Edit Selected Symbol
CTRL+Q|NetFlag VCC
CTRL+G|NetFlag GND
F8|Run the Document Simulation
CTRL+J|Open the Simulation Setting
CTRL+SHIFT+X|Cross Probe and Place
SHIFT+T|Open symbol wizard
ALT+F|Open footprint manager

**PCB**

**Shortcut**|**Function**
:-----:|:-----:
W|Draw Track
U|Draw Arc
C|Draw Circle
N|Draw Dimension
S|Draw Text
O|Draw Connect
E|Draw copperArea
T|Change To TopLayer; Change selected part to toplayer
B|Change To BottomLayer; Change selected part to bottomlayer
1|Change To Inner1
2|Change To Inner2
3|Change To Inner3
4|Change To Inner4
P|Place Pad
Q|Change canvas unit
V|Place Via
M|Measure
H|Highlight Net all the time, press it again cancel highlight
L|Change Route Angle
Open layer manager| 
CTRL+Q|Hide/show network text
SHIFT+M|Remove All Copper Area fill data
SHIFT+B|Rebuild All Copper Area
SHIFT+D|Move Object(s) by reference point
SHIFT+G|Display track length while routing
SHIFT+W|Show favorite track width while routing
SHIFT+R|Change routing conflict
SHIFT+S|Toggle layers which is not active
SHIFT+Double Click|Delete selected track segment
CTRL+SHIFT+V|Paste object(s) and keep the prefix, and hide the ratline layer
CTRL+SHIFT+SPACE|Change routing angle, same as hotkey L
CTRL+ALT+L|Enable all layers
# Standoff and Mounting Holes
* Standoff Distance: Standoff distance must be divisible by 0.1" / 2.54mm relative to each other
* M3 Screw Spec
* Standoff Inner Diameter: 0.128in / 3mm
* Standoff Outer Diameter: 0.160in / 4.064mm

# Layer Count
* 2 layers at most
   * most likely do not need more than this
* 3 or more layers must need approval from the EE lead
   * For 4 layer boards: all trace must be routed through the top or bottom so they can be easily cut if necessary

# Per Power Board System
1. Battery Voltage Measurement Circuit
2. Current Measurement Circuit
3. Voltage Regulation

* All subsystems will have independent battery system
* Buck convertors will be used to provide DC - DC voltage conversions for necessary connections 
* Try to avoid linear regulators (use if a really clean signal is needed) because of efficiency / thermal concerns
* Motor Controllers connected directly to power rail of each system
* Regulation of voltages to DC motors accomplished through pulse-width modulation of motor controllers
   * Input voltage of main power rail will be stepped down to proportional voltage that can be safely stepped down to an ADC via LM431 adjustable precision zener shunt regulator and voltage divider
   * Necessary to monitor exact voltage of power input regardless of charge remaining on battery and therefore PWM duty cycle necessary to apply desired voltage to any given motor on rover

![image](https://user-images.githubusercontent.com/48102030/198449595-2d102d29-d6ac-4716-b44b-d3bb00c0581c.png)

# Surface Mount or Through Hole Components
**Surface Mount components are preferred over through hole**

### Surface Mount Devices (SMD)
* Components are placed directly on board
* Spacing between components are small
* Allows for a more compact board

### Through Hole Technology (THT)
* Traditional components for electronics
* Long lead to insert into drill holes
* Flexibility due to large spacing and easy to assemble

# Passive Components
* All components will be 0603
* For other component sizes need approval from EE lead
* E96 (1% tolerance) resistors will be used on any design
* Check with EE lead before ordering components
* SJSU Robotics standard components: [found here](https://oshwlab.com/SJSURobotics2020/e12-bom)

# Digital and Analog Signal Isolation
Digital signals are to be kept as far away from analog signals as possible

# Decoupling Capacitor
Every single IC **must** have decoupling, ceramic capacitor of 100nF between VCC and GND near the IC itself. Prefer the dielectric types X5R or X7R when possible
![image](https://user-images.githubusercontent.com/48102030/198456569-0e8347bd-7b5b-4d48-99e7-388a232020f0.png)

_[Image credits](https://www.protoexpress.com/blog/decoupling-capacitor-use/)_
# Trace Routing Guidelines

Online calculator for trace widths: [Trace Width Calculator](https://www.4pcb.com/trace-width-calculator.html)

Online calculator for trace resistance: [Trace Resistance Calculator ](https://www.allaboutcircuits.com/tools/trace-resistance-calculator/)

Always use an online calculator to estimate the trace size for the estimated current that will be passing through your route. Thickness (FR-4 .062 1 Oz Cu Standard Temp) calculator.html use a base of 45C and a max temperature rise of 45C.

Typical Trace Sizes The DipTrace default trace size of 10 mils is adequate for most things. In general, trace widths of 10 to 20 mils are used for traces carrying 10 to 20 mA and 5 to 8 mils for traces carrying less current than 10 mA.

### Routing Rules
* No trace shall be smaller than 5 mils, use this sparingly
* Power traces should be at least 30 mils. Try to make power traces as short as possible as the resistance in the trace causes voltage to be lost especially at higher currents
* Traces should also never make right angles. 45 degree turns preferred

![image](https://user-images.githubusercontent.com/48102030/198459449-faa33a9a-d9da-46f5-b38b-2db8d87f0fe9.png)

_Example PCB: Power 30mil, Digital 10mil_

* All non-analog traces that traverse an x-y space occupied by another trace must cross at 45 degrees
* All traces carrying analog signals that traverse an x-y space occupied by another trace must cross at 90 degrees
* ALWAYS keep traces carrying analog signals away from those carrying high current or high voltage
* All signals must be partially routed through the top or bottom layer of the PCB. This allows for better debugging and rework if necessary

Note: Thermal vias are a way to reduce thermal resistance of the board
# JTAG Debug Ports
All subsystem boards with a JTAG debug capable microcontroller must include a JTAG connector to allow firmware debugging. 

See IDC Connector - 1.27mm pin pitch for the specific connector

[What is JTAG / SWD? ](https://developer.arm.com/documentation/101636/0100/Debug-and-Trace/JTAG-SWD-Interface)

# Debug Port

# Connector and Component Labels

# Indicator LEDs

# Connectors

# Wiring 

# USB Type C