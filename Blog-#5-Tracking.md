# Fiducial Tracking
Before we wrote any code that tracked people, we used [fiducial markers](http://en.wikipedia.org/wiki/Fiducial_marker) to simulate a person in order to demonstrate the kind of behavior our robot could display given it was tracking something or someone. We wrote a script that would send the robot to a fiducial marker, but this turned out to be so trivial that we decided to instead show it moving towards a moving target. In [this video](http://youtu.be/PxT1Vm_jXqw),  Vivek has attached a fiducial to his leg, to really simulate how the fiducial are a stand-in for full-blown human detection.

# Skeleton Tracking and Pose Detection
Of course, requiring people to wear little tags is far from ideal, so we utilized the [OpenNI library](http://wiki.ros.org/openni_tracker) to get skeleton recognition and pose detection. How it works, overall, is that once the system is calibrated to track a user, it publishes the location of their various recognized body parts, and our script currently tracks that and outputs whether or not the suer is currently in some pre-defined pose. We filmed multiple videos that show this in action. Note: the text on the monitors is pretty unreadable, but our script's output start with a tab when no  pose is detected and is flush with the left margin when there is a pose detected, so it should be easy to tell at a glance what's going on.

* [This video](http://youtu.be/pWXjRiICZoY) shows the very basics - we demonstrate how hitting a pose we settled on will change the output on the screen in real time.
* [This video](http://youtu.be/M73MIrL4s6c) shows the effects of obstacles on our pose detector.
* [This video](http://youtu.be/eX-5InU14ds) shows the maximal effective range of the detector.
* [This video](http://youtu.be/vA_i0QCzufM) shows how detection can also be limited by user rotation.

Currently, the detection is done by a turtlebot sitting on a shelf, and outputs only text. However, ideally we would have a dedicated kinect detecting poses, and our bot would listen to the output and use it in deciding how to act.