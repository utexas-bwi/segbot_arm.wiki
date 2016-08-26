
1. Every time you start working with the robot, you should disconnect it from charging at the wall. Find the white connector from the battery charger and disconnect the battery. Please detach by holding the connectors only, and don't pull the connection apart using the wires as they may break off. 
2. Start the laptop and login
3. Turn on the arm and home it pressing the green button
4. Turn on the base pushing the green button first and then the yellow button
5. Open a new terminal and run:  
   <code> roslaunch segbot_arm_launch xtion.launch </code>
6. Check in a separate terminal if the xtion topics are running: <br> <code> rostopic list | grep "xtion" </code>
7. Then launch the arm running: <code> roslaunch segbot_arm_launch segbot_v2.arm.launch </code>
8. Look in rviz to insure that no errors have occurred and localize the robot
9. Check if the arm is back drive able by pushing it to see if it launched correctly 