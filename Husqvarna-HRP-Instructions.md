# General information
## How to turn ON/OFF the HRP
- **Turn ON the HRP**: Set the main switch in position 1
- **Turn OFF the HRP**: Set the main switch in position 0

## How to charge the HRP
1. Connect the charging station
2. On the HRP, set the main switch in position 1
3. Place the HRP in the charging station to charge its battery

## How to remove the HRP from the charging station
1. Press the red STOP button on top of the HRP
2. Pull the HRP out of the charging station.

**Do not lift the HRP while it is parked in the charging station.**

## How to access the control panel
1. Press the red STOP button on top of the HRP

## How to stop the HRP while moving
1. Press the red STOP button on top of the HRP
2. Close the lid to reload the STOP button before driving the HRP again

Source: HUSQVARNA AUTOMOWER® 420/430X/450X OPERATOR’S MANUAL

# How to disable the loop wire check
Loop wire: The boundary wire system makes sure the HRP always stays inside its boundaries in all weather and land conditions. It is also very easy to set the boundaries and define your cutting area. If you do not want to use HRP robot with loop wire follow these steps:

1. Access the control panel by pressing the STOP button
2. Enter the PIN (default is 1111)
3. Press the "MENU" button once to access the menu
4. Press and hold "7" and "9" simultaneously until a new item pops up in the menu... it typically takes about 2 seconds
5. Press "OK" to access the hidden menu
6. Navigate to "Special Settings" and press "OK"
7. Press "OK" to select "Override loop detection"
8. Press "OK" to confirm this setting
9. Press "BACK" multiple times until you are back to the main menu
10. Press the "START" button
11. Close the lid to reload the STOP button

# How to drive the HRP using ROS
0. Install ROS (http://www.ros.org/) on the target computer (i.e., the computer to be connected to the HRP)
1. Get the package **hrp.2015-11-27-11-45.tar.gz** from the EMAROlab staff
2. Unpack and build the ROS package **hrp.2015-11-27-11-45.tar.gz** on the target computer. You might need to install some packages if you don't already have them in your computer. For example:

    a. [for nmea_msgs] go to https://github.com/ros-drivers/nmea_msgs
    b. download the folder in the 'src' folder of your catkin workspace. After that build the catkin work space.
•	For CGAL installation for linux follow the following steps
o	For instance in debian/Ubuntu, use apt-get in the following way:sudo apt-get install libcgal-dev
o	To get the demos use:sudo apt-get install libcgal-demo
Connect the USB cable from the robot to the PC
Make sure that the serialPort and i2cbus defined in the launch file (am_driver/launch/automower_hrp_tracking.launch) match those on your target computer.
Activate the USB port communication using the next command:sudo chmod 666 /dev/ttyACM0
Run the ROS program rosrun am_driver am_driver_node
Follow the steps to run the HRP robot without loop wire.
For teleoperation with the keyboard run the ROS program: rosrun am_control key_teleop.py

- Unpack and build the delivered HRP package on the target computer
- Connect the USB cable from the robot to the PC
- Make sure that the serialPort and i2cbus defined in the launch file (am_driver/launch/automower_hrp_tracking.launch) match those on your target computer.
- Activate the USB port communication using the next command:`sudo chmod 666 /dev/ttyACM0`
- Run the ROS program `rosrun am_driver am_driver_node`
- For teleoperation with the keyboard run the ROS program: `rosrun am_control key_teleop.py`


# Published topics: 

* /odom                   - position of robot given encoder data 
* /loop                   - status of boundary loop sensors
* /sensor_status          - status of collision sensors 
* /wheel_encoder          - ticks read from the automower

# Subscribed topics:

* /cmd_vel            - speed to assign to mower (linear and angular)
* /cmd_mode           - mode of control for mower 

# Author:

This tutorial has been written by Luis Enrique Coronado Zuniga.