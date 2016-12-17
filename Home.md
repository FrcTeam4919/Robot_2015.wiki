FRC Team 4919 Robot for the 2015 Competition

TODO: Add the design.

The software modules: autonomous, lift and grab subsystems, and teleop commands.

The video of the robot showed the following things issue which seem to attributed to the software:
* The grabber is closing when the robot is enabled and there is no open grabber method
* The lift quickly rises to the top and tries to keep going

We need a plan for completing the software work between now and competition day and a strategy and plan for getting the new code onto the robot at the competition. 

We could use a table mapping of the functions of the of the robot to stitches on the Joystick.  We’ll also need to plan to add additional commands on the joystick.

Addendum:
The plan for completing the software work between now and competition day should list all the work to be completed, who would do the work, and when it needs to be done. The strategy and plan for getting the new code onto the robot at the competition should include what need to be brought to the completion, what processes/procedures need to be followed, how to verify the software works as intened with the robot. The plan for software work at the competition will need to be coordinated all teammates be wanting access to the robot for driving practice, and  modifying the mechanical, electrical, and pneumatic components.

Autonomous
What is the plan or strategy for driving the robot to desired locations?
Incorporate the playing field map Tessiana created
Continue the work Danny started on the autonomous Commands

Grabber systems and related commands: 
Investigate reasons why the grabber is closing when the robot is enabled
add open and close  grabber method of the driver to use

Lift System and related commands
Why is the lift engaging when the robot is enabled.
How can the PID controller be ‘tuned’ to raise the the lift slowly
Why have we not seen the lift lower?
Investigate why the top limit switch did not seem to stop the lift.
investigate ways to implement an up and down buttons.

Bag and Tag Night
During the powered test we did not get the grabs arm working and the lift was oscillating. Using a multimeter we determined the potentiometer was not connected correctly. So, in a second flurry of activity we re-soldered the potentiometer, changed some of the PID values in the code, replaced the compressor, added 3 of the 4 sets of numbers and made additional modifications to the arms. For our second test, we could grab the tote and the lift mechanism worked. The lift did not seem to stop at the top and the tote fell out, but the the functions of the major systems were working. We bagged the robot shortly after 10pm.

We took notes of things needing work between now and the competition or at the competition: 
* Add plexiglass and numbers on left side of robot.
* The left side wheels were loose, we may need to look at why they 
* Limit switches did not seem to be working
* Reattach solenoids - maybe with more accessible mounting for quick a release of the tote
* Center the potentiometer with the center of the lift.
* Baseline the lift height voltages from the lowest setting 
* Tune the PID: http://wpilib.screenstepslive.com/s/4485/m/26401/l/255413-pid-tuning-with-smartdashboard