# Autofence Requirements Specification

##System Requirements
###The system shall be implemented in the form of an automated fence solution:
* The user shall enter length in the metric (mm) or imperial (inch) units of measure
* The System shall automatically move the fence to the user-specified length without any further user intervention with the fence
* The system shall allow for a maximum set time between to given lengths not to exceed 12*(delta)/second where delta = the distance between the old set point and the new set point in units of inches

###The user interface shall implement a touch screen interface
* The interface shall be graphical in nature
* The user interface should be easy to read, touch, and operate in in industrial setting

###The system shall support an automatic mode 
* Automatic mod shall be capable of selectively cutting material to length in accordance with "Cutlist Algorithm" (TBA/see below)
* The system shall notify the user of the length of material cut to allow for clear labeling and sorting

###The system must support a manual mode 
* Manual mode shall allow the user to operate the saw-fence assembly as a normal chop saw, to cut material to length at 90-degree angles

###The system shall be accurate to +/-0.010 inches of nominal cut length

##Cut Process Requirements
![Cut Process Flow Chart](https://github.com/jordoC/autofence/wiki/diagrams/cut_process.jpg)
