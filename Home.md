# Lab 6 - Simple Robot Sensing and Movement

# By: Amelia Bolin, James Nichols, and Thomas Ruggles
# Summary
Lab 2 focuses on the build of a line-sensor robot that moves along a line using light sensors on the bottom of the body, two motors that power two wheels, and an arduino board. There are many other parts to the build in order for the robot to function successfully. Proper assembly is crucial to the performance of any motorized machine, even if the action requested of it is automated. Below are the assemble procedures for the robot, as well as the soldering portion of the build.
# Materials
The materials used to construct the vehicle are as follows
1. 2 Rear Motor Mounts
2. 2 Front Motor Mounts
3. 2 Motors
4. Bottom/Top Chassis Plate
5. 2 Wheels
6. 4 Spacers
7. M/F Connection Wires (Various Colors)
8. Arduino Board
9. Battery Pack/Batteries
10. Power cord
11. Soldering Iron Kit
12. Light Sensors
# Assembly Procedures
1. The rear motor mounts are slid over the side of both motors being careful to not pinch the wires. The mounts are then turned and snapped into place with the wires centered in the gap in the mount mount as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/Picture1.png)![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/Screen%20Shot%202019-01-31%20at%201.08.01%20AM.png)
2. The Front Motor Mounts are then attached to the motors via the protruding eyelet on the front of each  Motor ensuring the rounded sides are facing the direction as the rear motor mounts as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7922.jpg)
3. The motor assemblies are then attached to the bottom chassis plate by snapping them into the horizontal slots on each side of the plate, shown below. The wheels are then attached to the motors.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7923.jpg) ![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7924.jpg)
4. The two line followers are then placed in the line follow mount and mounted to the front of the bottom chassis plate as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7925.jpg) ![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7926.jpg) ![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7927.jpg)
5. The jumper cables were then attached with a black wire on GND, a red wire on VCC, and a white wire on OUT for each line follow as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7925%20copy.jpg)
6. The four batteries were inserted into the battery holder which was attached to the bottom chassis plate with the battery pack clip as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7929.jpg)
7. The nub caster was then attached to the bottom of the bottom chassis plate as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7930.jpg)
8. The four side struts were then inserted into the four corner slots on the bottom chassis plate as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7931.jpg)
9. The cables for the left line follower and left motor were then routed through the left hole in the top chassis plate while the cables for the right motor and right line follower were routed through the right hole as shown and the top chassis plate was attached.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7936.jpg)
10. Two four by four headers were then soldered onto the power supply board on opposite sides pointing downwards as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7934.jpg)
11. One one by two header was soldered onto the power supply pointing upwards as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7935.jpg)
12. Using the adhesive the full breadboard was mounted to the front of the vehicle with the power supply placed on one side of the board with both two by two header pins inserted into the power and ground rails as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7933.jpg)
13. The TB6612 h-board was then inserted into the center of the bread board ensuring each pin is inserted into a separate rail as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7933%20copy.jpg)
14. The RedBoard was then installed onto the top chassis plate as shown.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/IMG_7932.jpg)
15. The boards were then wired as specified in the chart below.
![](https://github.com/jtni225/BAE305-Sp19-Lab2/blob/master/Chart.png)
16. The battery cable was connected to the power supply board and the vehicle was powered on.
# Test Equipment
Code supplied by Dr. Dvorak was used to test if the robot functioned once the build was complete
# Test Procedures
Dr. Dvorak connected the robot to his laptop via the USB port on the RedBoard and uploaded the test code. The robot was then powered on and observed for motion and change in wheel velocity in response to inputs from the line sensors.
# Test Results
The result of this project was a working robot that successfully responded to the test program. 
# Discussion
Our largest deviation from the instructions was our choice of wires. Instead of using a M/M and then F/F connection to the lines sensors as instructed, we used one M/F connection to simplify our design. Another important decision was the orientation of our arduino board. Orienting the power supply connection towards the same of the side of the battery pack as the connecting wire allowed an easier connection with less stress on the wires. Our design decisions were made to produce the most successful product: a robot with secure connections and structure to produce reliable performance in lab.