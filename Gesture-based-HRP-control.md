## Required Hardware

1. HRP-enabled mower;
1. Android smartwatch;
1. Android phone;
1. Laptop with Ubuntu distribution.

## Required Software
1. [IMU Stream]
1. [MQTT ROS Bridge]
1. [Gesture based controller]
1. [AM Drivers]

## Setup Guide

1. Follow the [IMU Stream] guide to properly install wearable and mobile apps;
1. Clone in the _src_ folder of your _catkin workspace_ the [MQTT ROS Bridge], [Gesture based controller] and [AM Drivers] repositories;
1. Build your catkin workspace

    ```bash
    catkin_make
    ```

1. Install the Mosquitto broker has described in the [MQTT ROS Bridge] repository;
1. Connect the target computer to the HRP-enabled mower with a USB cable;
1. Activate the USB port communication with the command;

    ```bash
    sudo chmod 666 /dev/ttyACM0
    ```

1. Disable the [loop wire check];
1. Rune the roscore;

    ```bash
    roscore
    ```

1. Run the _am_driver_;

    ```bash
    rosrun am_driver am_driver_node
    ```

1. Run the _hrp_gb_controller_;

    ```bash
    roslaunch gesture_based_controller hrp_gb_controller.launch
    ```
 
1. Connect Smartphone and Laptop to the same WiFi network;
1. Check the Mosquitto broker status;

    ```bash
    sudo service mosquitto status
    ```

1. If the Mosquitto is not running, start it;

    ```bash
    mosquitto
    ```

1. Start the _imu_bridge_;

    ```bash
    roslaunch mqtt_ros_bridge imu_bridge.launch
    ```

1. Start _IMU Stream_ app on the smartwatch and press start, IMU data stream will appear on the monitor;
1. Start _IMU Stream_ app on the smartphone and press _MQTT comunication_;
1. Insert the IP of your laptop, leave default port 1883 and empty the user/password fields;
1. As soon as you press the _Start_ button the communication between the smartphone and the computer is established and the gesture-based controller starts working.

## Further readings

1. [Huqvarna HRP Instruction](https://github.com/EmaroLab/docs/wiki/Husqvarna-HRP-Instructions)

## Authors

- [Alessandro Carfì](https://github.com/ACarfi), dept. DIBRIS Università degli Studi di Genova (Italy), alessandro.carfi@dibris.unige.it
- [Barbara Bruno](https://github.com/bbbruno), dept. DIBRIS Università degli Studi di Genova (Italy), barbara.bruno@unige.it


[IMU Stream]:<https://github.com/EmaroLab/imu_stream>
[MQTT ROS Bridge]:<https://github.com/EmaroLab/mqtt_ros_bridge>
[Gesture based controller]:<https://github.com/EmaroLab/gesture-based-controller>
[AM Drivers]:<https://github.com/HusqvarnaResearch/hrp/tree/master/am_driver_legacy/src>
[loop wire check]:<https://github.com/EmaroLab/docs/wiki/Husqvarna-HRP-Instructions#how-to-disable-the-loop-wire-check>