FRC Team 4919 Robot for the 2015 Competition

TODO: Add the design.

The software modules: autonomous, lift and grab subsystems, and teleop commands.

Here are some helpful videos to get software team up to speed. The workshops include examples of a grabber and lift systems: http://www.usfirst.org/roboticsprograms/firstplace/frc-kickoff-workshops. Start with section 3 about RobotBuilder.

Installing Eclipse http://www.usfirst.org/sites/default/files/uploadedFiles/Robotics_Programs/FRC/Game_and_Season__Info/2015/Installing_Eclipse_C_Java_for_FRC_2015.pdf

Github
* Download client
* Create new repository called MyRobot new BSD license,  in the  MyRobot page click clone to desktop make note of where stored
* Open eclipse and run WPILIB-> Run RobotBuilder
* In RobotBuilder properties change Team Number, eclipse workspace, and wiring file, save to same git workspace
* Notice question marks
* In github client commit add summary and description and click commit and sync
* Notice change in eclipse

Autonomous
What is the plan or strategy for driving the robot to desired locations?


bag and tag and tags
Because responding db34a2b50c to the question “What software is on the Robot?” programmers created the concept of tags. So 


http://git-scm.com/book/en/v2/Git-Basics-Tagging

By default, the git push command doesn’t transfer tags to remote servers. You will have to explicitly push tags to a shared server after you have created them. This process is just like sharing remote branches – you can run git push origin [tagname].
https://wpilib.screenstepslive.com/s/4485/m/13810/l/241909-using-limit-switches-to-control-behavior

Last weekend the build team completed the chassis and the electrical and software teams tested the drive train and it was not behaving as expected. The software team also added the code for the lift system and started working on the autonomous code. We found we should not rely on the GitHub Client to sync changes from the remote repository and instead use the command line to pull and push -always “git pull” before “git push” 

Drive Train was not behaving like we expect - to troubleshoot we should reseat the PWM cables, and triple check the wiring.The software team should double check the code and set the gyro input to 0 in the DriveTrain system call to robotDrive41.mecanumDrive_Cartesian( , , , , 0). For some reason the gyro output was not showing in the dashboard so it would be easy to remove it in the code. Next weekend we can compare the actions of the drive train with the expected to see if it provides clues. http://www.robot-shop.com/media/files/PDF/secification-sheet-for-andymark-mecanum-wheels-am-0081.pdf

Lift subsystem: assign  joystick buttons to the command groups.

Autonomous - We took note of the commands needed, now we need to implement them.
Use robot builder to add the additional commands needed for driving, e.g. Drive forward, strafe right, ... add the drive commands to the DriveTrain system.  The following videos illustrate this:
4 - RobotBuilder - Creating advanced commands http://youtu.be/voleDDtwcfk?list=PLYA9eZLlgz7t9Oleid2wtlgnvhGObeKzp
5 - RobotBuilder - Create commands for driving the robot  http://youtu.be/NquObtM1bXg?list=PLYA9eZLlgz7t9Oleid2wtlgnvhGObeKzp

Last weekend the software team got the drive train tested and the pneumatics coded. We dealt with an issue using GitHub. Our computers were out of sync with the repository so we used the following commands to get back in sync (destructively- we did not keep changes on our computer):
  git stash - remove our modified tracked files.
  git pull - downloads and incorporates changes. 

We discussed way forward for PID and command groups. Our feedback mechanism is a 10 turn potentiometer. We discussed the sensitivity in terms of volts/degree. In the following thread (http://www.chiefdelphi.com/forums/showthread.php?t=125824), it turns out it may be better to think in terms of degrees/volt, 720 degrees per volt for us. This thread also reinforces that we need to center the potentiometer with the range of motion. We created a table of the set points we needed and was working to add the height in inches based on the game piece heights. 

This leads to questions for the build team:
*  With one turn of the spindle how far does the lift system travel in height?
* How many turns of the spindle is needed to travel the height of the lift system?

It looks like we need to change our lift command from generic commands to stepping commands unless we figure out another way to use a single stepping command  We may be able to find an example where another team has used a single setpoint command and passed  as an input variable the point to be set. See the stepping command in https://wpilib.screenstepslive.com/s/4485/m/26402/l/255449-setpoint-command.

The video of the robot showed the following things issue which seem to attributed to the software:
* The grabber is closing when the robot is enabled and there is no open grabber method
* The lift quickly rises to the top and tries to keep going

Grabber systems and related commands: 
* Investigate reasons why the grabber is closing when the robot is enabled
* add open and close  grabber method of the driver to use

Lift System and related commands
* Why is the lift engaging when the robot is enabled.
* How can the PID controller be ‘tuned’ to raise the the lift slowly
* Why have we not seen the lift lower?
* Investigate why the top limit switch did not seem to stop the lift.
* investigate ways to implement an up and down buttons.

We could use a table mapping of the functions of the of the robot to stitches on the Joystick.  We’ll also need to plan to add additional commands on the joystick.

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