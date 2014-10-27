#Projects With Similar Componenets
* Pi Robot - [Listens to navigational voice commands](http://www.pirobot.org/blog/0022/)
* Transistor - [Listens to voice commands](http://www.transistor.io/turtlebot-with-voice-control.html)
* Maxwell - [Goes to locations it hears](https://github.com/mikeferguson/maxwell/blob/sixdof/maxwell_navigation/nodes/goto.py)
* If we decided to pursue the stretch goal of navigating towards any person who gives an appropriate voice command, [this tutorial](http://www.iroboapp.org/index.php?title=Adding_Hokuyo_Laser_Range_Finder_to_Turtlebot) showing how to use a range finder could be useful

# Move-to-Region Tool
This week, we created some ways to interact with a turtlebot by sending it to particular regions on the map. [This video](https://www.youtube.com/watch?v=CTNYf0JgCwE&feature=youtu.be) shows how new regions can be created from the command line, and how regions can be clicked on to send the turtlebot to them. It is also possible to send the robot to a named region using the command line, as shown in [this video](https://www.youtube.com/watch?v=8iAKiAKjTDE&feature=youtu.be). Another video of the robot deftly navigating its environment can be found [here](https://www.youtube.com/watch?v=HpalhS9rwOk&feature=youtu.be); as you can see, it does not simply go in a straight line, but rather plans a path that ensures it will gracefully reach its destination without bumping into anything.

Regions are represented as a circular area around a center point. By default, all regions are 1m across but can be defined to be otherwise. When instructed to move to a region, it moves to the center of the region. We perform navigation using the turtlebot's built-in navigation functionality.