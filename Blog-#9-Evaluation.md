#Functional
###Goals
A user should be able to call over the Trashbot from anywhere in the designated area and it should be able to detect the user and navigate to within arm's reach of them in a reasonable amount of time.
We want our system to be able to recover from failure in navigation.

###Protocol
1. A user calibrates their body with the skeleton tracker and sits down at a desk in the center of the field of view, in view of the external Kinect. They request the Trashbot to come over to them by verbal, then gestural command. When the robot arrives, they throw the trash away, and command the robot to leave. 
2. Repeat step one four more times.

###Measurements
We time three different intervals:
* **T1**, time from user first issuing a voice command to the robot starting to navigate
* **T2**, time from the robot starting to navigate to the robot arriving near enough so the user can use the trash can
* **T3**, time from the user issuing voice command for the robot to leave to the robot arriving back at its base

###Sample Results
We carried out this test twice, making improvements after the first and testing their effect. Here is the first set of results:
![](https://raw.githubusercontent.com/daphnak/WildCats/master/images/pre-chart.png)

We saw that T3 was unacceptably high overall, and had an incredibly bad outlier. We made some technical changes to attempt to overcome this, and got the results below:
![](https://raw.githubusercontent.com/daphnak/WildCats/master/images/post-chart.png)

T2 and T3 both had noticeable improvement, and there were no spikes of awfulness. Overall, we were pleased with the results because the only interval that requires user attention, T1, was quite short on average, and the others were acceptable as well.

#Usability and UX
###Goals
We want our system to be usable by the user the first time they use it, given instructions. 
* The user should feel that their commands are being registered and that the system is snappy and responsive.
* The user should feel that the system is useful once they are seated some distance away from the trash can.
* The user should feel that the system more convenient than walking over to a trash can in all cases where the user is more than some threshold away from the trash can.

###Ideas to Evaluate
* How does the user know that the robot is waiting for a pose?
* How quickly can a new user learn to use the system?
* How far away from the trash can would you have to be to use Trashbot instead of just walking over to throw away your trash?

###Protocol
1. A user calibrates their body with the skeleton tracker and sits down at a desk about five feet away from the kinect.
2. They request the Trashbot to come over to them by verbal, then gestural command.
3. When the robot arrives, they throw the trash away, and command the robot to leave.

Repeat steps 1-3 twice more, once at 10 feet away, and once at 15 feet away. Have the same user perform this experiment for each trial.

###Measurements
After performing all the trials, the user answers the questionnaire below. Additionally, we make a record of any times when the user seems frustrated or confused by the system.

####Questionnaire (All rating-based questions are on a Likert scale)
* I like using Trashbot. [Rate on a scale of 1-5]
* Interacting with the Trashbot system feels natural. [Rate 1-5]
* Trashbot is useful. [Rate 1-5]
* The amount of time it takes to use the Trashbot system is reasonable [Rate 1-5]
* If you were four feet away from the trash can, would you use the Trashbot system to throw away your trash? Why?
* If you were twenty feet from the trash can, would you use the Trashbot system to throw away your trash? Why?
* If the trash can were in a different room, would you use the Trashbot system to throw away your trash? Why?
* If the Trashbot system were twice as fast, would it make you more likely to use the system?