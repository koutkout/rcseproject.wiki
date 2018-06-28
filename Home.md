Welcome to the rcseproject wiki!
 

# 1.       PURPOSE OF THIS PROJECT
## Problem statement
A construction consisting of two steps motors and one servo motor that are all attached to a pen and with the right motors control should be able to draw on paper. Consider easy geometric objects, Lissajous curves and complex mandala drawings.
 
## Introduction
This documents is being written to describe the requirements, functionality and goals of  Mandala Designer  which would be able to make different design patterns on a paper as per input given by a user. With a combination of a hardware structure, controlled by software, the product will be able to draw different design patterns.dfasdadfsasdasdf
 
## Goals:
This project designs a unit which would be able to draw on a paper. It should be able to draw easy geometric objects, Lissajous curves and complex mandala drawings.
 
# 2. USERS OF THE PRODUCT
 
Anyone with a little knowledge about computers and is interested in drawing or making a design on a paper can use this unit.
 
# 3. CONSTRAINTS
## 3.1 Hardware Constraints:
The two step motors and servo motor should be controlled by the microcontroller
2.   Movements of the motors should control the attached pen
3.   The microcontroller should accept user input and control the motors accordingly.
5.   The paper size that we can draw on is limited by the coverage that our two step motors (taken from DVD) are able to cover which is 5cm. So the maximum area that we can cover is 5cmx5cm
6.   The speed of drawing is limited to the speed of the step motor that we have and most step motors that are taken from DVDs have a maximum of 20-24 steps per revolution????
7.   We need the system to be connected to an external computer/laptop because it can’t operate alone. 

## 3.2 Software Constraints:
Micro-controller has a limited memory so it is not possible to store complex drawings on it. 
We have assumed that each line of G-Code will be limited to 512 characters which is something that can be changed easily in the code as a constant.
We have to use an external program like inkscape to generate the G-code and we need a program to load the G-Code to our system.
 
# 4.       FACTS AND ASSUMPTIONS
 
## Facts
The two step motors and the servo motor which control the movement of the pen on the paper is controlled by the microcontroller
 
## Assumptions
We assume that anybody who is going to use the system to have read the manual that we will write and have some knowledge about similar systems. 
We assume that the pen is full and able to draw otherwise nothing will come out.
We assume that the paper thickness is appropriate and might not be scratched by the pen (we assume the user has already tried them separately)
 
# 5.       SCOPE OF WORK
 
This project is divided into two parts. It has the hardware part and the software components.
 
## HARDWARE COMPONENT
The hardware part consists of the design of a circuit which controls movement of the pen. This forms the physical part of the unit.
 The whole construction of the platform where the motors will be mounted.


## SOFTWARE COMPONENT
 
The software component of this project is made up of code written in arduino IDE to control the arduino microcontroller.
The software component that allows us to send the G-Code to Arduino. 
 
 
# 7.       FUNCTIONAL REQUIREMENTS
 
## 1.       USER INPUT
Rationale: Accepts G-Code file (that could be produced by inkscape) as a user input. The G-Code has the description of the object that should be drawn on paper.  
Fit Criterion: The unit should be idle before the user can enter the required shape information. This means the unit will not accept input while  it is drawing
 
## 2.       PLACING PEN IN HOLDER
Rationale: A pen is required to draw the actual design on the paper.
 
Fit Criterion: A pen should be placed in the pen holder before the user starts to use the unit. The pen should be able to draw. The pen should be compatible with the mounted paper. 
 
 
# 8.       OPERATIONAL REQUIREMENTS
 
The finalized requirements are as follows:
 
a.       System will be able to draw geometrical shapes, curves and designs. It should be able to draw complicated things that can be drawn on the inkscape program.
c.       Pen is attached to a pen-holder which is controlled by motor and is used for drawing on paper by moving in xy-plane.
d.      System would be able to keep track of the measurement given by a user for geometrical shapes.
e.      The output will be a design drawn on with a desired shape and dimensions.?????
 
 
 
 
# 9.       TASKS
The task for this project is divided into two parts. The hardware and software task.
 
## HARDWARE TASK
 
A construction consisting of two steps motors and a servo. Here are the main steps:
Dismantle the two DVD-DRIVES and obtain the step motors from them.
Prepare the platform for mounting the step motors and the servo. It should consists of two planes, one horizontal and one vertical and they are perpendicular to each other. 
We need to be able to install a pen holder that is used to attach the pen to the vertical plan. 
We need to be able to install a surface on which we can mount the paper.
Wiring the steps motors and servo to the motor shield and then connecting the motor shield to the arduino board.
Fig 1![Figrue 1](https://drive.google.com/file/d/12KnLb4ickQ44sRvBbDZQEfKGx_Der9Pm/view?usp=sharing)
 
 
Some of the electrical components are listed below
 
1.       Servo motor
2.      Two step motors
3.     Motor shield L293D
2.       Arduino Uno board
3.       Jumper cables and connectors
4.       Computer and connector to arduino
5.       Power supply
6.  Screws and nuts. 
7 Cables
 

## SOFTWARE TASK
 
The software task is some codes written in the Arduino IDE to control the operation of the microcontroller. A snapshot of the arduino IDE is shown below
 
![Figure 2](https://drive.google.com/file/d/1S9hHzma668uKGpzHiXel5OxYIH3WjokC/view?usp=sharing)
Fig2
 
 
 
 
Points about our next meeting with the supervisor.
we need to send him the document and ask for his feedback.
set an appointment with him to use equipment to dismantle the dc motors.
we need to discuss current usage and what kind of external power supply we can have. 
https://www.youtube.com/watch?v=opZ9RgmOIpc
# 10.   REQUIRED ITEMS:
 
For  this project, the items we require from the supervisor include
a.       Arduino Uno Microcontroller
b.      Cables to connect Arduino with computer
c.       2 Servo Motors
d.      Laptop/ computer
e.      Paper and a  pen for drawing
f.        A construction capable of movement in the x and y plane controlled by two servo motors

