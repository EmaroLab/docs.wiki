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

1. Run _am_driver_;

    ```bash
    rosrun am_driver am_driver_node
    ```

1. Connect Smartphone and Laptop to the same WiFi network;

**WORK IN PROGRESS**
1. [Huqvarna HRP Instruction](https://github.com/EmaroLab/docs/wiki/Husqvarna-HRP-Instructions)

[IMU Stream]:<https://github.com/EmaroLab/imu_stream>
[MQTT ROS Bridge]:<https://github.com/EmaroLab/mqtt_ros_bridge>
[Gesture based controller]:<https://github.com/EmaroLab/gesture-based-controller>
[AM Drivers]:<https://github.com/HusqvarnaResearch/hrp/tree/master/am_driver_legacy/src>