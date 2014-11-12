#Wizard of Oz Interface
This week, we created a Wizard of Oz (WoZ) interface for our project. As the name implies, this is an interface that lets us simulate the user story we want, without actually writing all the necessary backend behavior. Essentially, we are "cheating" by replacing the robot's autonomous actions with ones specified by an operator. This is, however, invisible to the user.

##~~Paper~~ Whiteboard Prototype
![Whiteboard Prototype](https://raw.githubusercontent.com/daphnak/WildCats/master/images/whiteboard-prototype.jpg)

##GUI Explained
![Annotated GUI](https://raw.githubusercontent.com/daphnak/WildCats/master/images/GUI_annotated.png)

###Future Work
Improvements we plan to make include:
* Making the map more comprehensible by adjusting the scale and showing the location of the external camera
* Changing the nav buttons' placement to be more sensible
* Making the page more atractive

##Video
In [this video](https://www.youtube.com/watch?v=Gp7F0AAd3N8&feature=youtu.be), we show our interface at work. Our user strikes a pose that he believes should summon the robot, and our hidden operator uses our GUI to direct the robot to our user. Our user then gives the voice command that he believes will send the robot back to its home position, and our operator once more uses the interface we built to make that happen.