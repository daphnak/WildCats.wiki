#Functional
*How long does it take for system to recognize that someone has trash to pick up.
*How much area does it cover?
*How much time does it take to get to the goal?
	:Time from "Navigating to goal" to "Waiting for Trash"\

We want our system to navigate the Trash bot to within arm's reach of the person who indicated it to come over.

###Goals:
A user should be able to call over the Trashbot from anywhere in the designated area and it should be able to detect the user and navigate to within arm's reach of them in a reasonable amount of time.
We want our system to be able to recover from failure in navigation.

###Protocol:
1. A user calibrates their body with the skeleton tracker and sits down at a desk in the center of the field of view, in view of the external Kinect. They request the Trashbot to come over to them by verbal, then gestural command. When the robot arrives, they throw the trash away, and command the robot to leave. 
2. Repeat step one four more times.
3. Additionally, we test the area of detection of the Kinect by repeating steps one and two four different desks around the room. For each of those, take a note if the person's location is unable to be detecte by the system

###Measurements:
We measure the amount of time it takes for the user to register their location with the system by timing from the moment the user begins saying "okay-wildcat" to the time it takes for the robot to start navigating.
	T("okay-wildcat" to start navigating)

We also measure the amount of time it takes for the robot to navigate to the user by timing from the moment the robot starts navigating to the moment the robot is near enough to the user for the user to throw away their trash.
	T(start navigating to close enough)