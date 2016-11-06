# General information:
- **Turn on the robot**: Set the main switch in 1 position
- **Turn off the robot**: Set the main switch in 0 position

- **Charging the Battery**: As soon as the charging station is connected, it is possible to charge the robotic lawnmower. Set the main switch in position 1. Place the robotic lawnmower in the charging station to charge the battery.

- **STOP Button**: The STOP button on top of the robotic lawnmower is mainly used to stop the mower when it is running. When the STOP button is pressed a hatch opens, behind which there is a control panel. The STOP button remains depressed until the cover is closed again.

**IMPORTANT INFORMATION**:
Do not lift the robotic lawnmower when it is parked in the charging station. It can damage the charging station and/or the robotic lawnmower. Press STOP and instead  first pull the robotic lawnmower out of the charging station before lifting it.

Source: HUSQVARNA AUTOMOWER® 420/430X/450X OPERATOR’S MANUAL

# Run the HRP robot without wire

- Open the LID pressing the STOP button
- Enter the PIN (by default is 1111).
- Press "MENU" button once to bring the menu.
- Now, press and hold "7" and "9" simultaneously until a new item pops up in the menu...typically 2 seconds.
- Press "OK" to access the hidden menu.
- Navigate to "Special Settings" and press "OK"
- Press "OK" to select "Override loop detection"
- Press "OK" to confirm this setting.
- Press "BACK" multiple times until you are out of the menus.
- In the menu, press the "START" button.
- Close the LID (i.e. the STOP button needs to be in high position)

# How to use ROS in the HRP robot using a USB cable.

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