# Installation

The software is divided into the `crues` python library with GPIO functionality and processing, and ROS packages which create the nodes and handle communication between nodes. These are essentially wrappers around functionality from the `crues` library.

To install the `crues` Python library, copy the `setup.py` and the `crues` directory to `~/crues_pi` on the Raspberry Pi (e.g. by running `deploy.sh`), cd into `~/crues_pi`, and run `pip install -e .`. Changes will then be applied automatically, so this only needs to be done once.


## Dependencies

The `crues` library requires `RPi.GPIO` (`pip install RPi.GPIO`) for interacting with the Raspberry Pi's GPIO pins.

The ROS packages require `rospy` and `std_msgs`, which should come installed with ROS.


# Deploying updates

The `deploy.sh` script should copy any updated files to the Raspberry Pi, including changes in the `crues` library and changes to the ROS packages in `ros_pkgs`. Add IP address of target device as argument. You may need to install sshpass first with `apt install sshpass`.


# ROS nodes, topics and messages

Overview of ROS nodes and topics used as well as custom message types.

## Motors

ROS topic for motor control is `/motor_control`. This should contain messages of type `motor_control/MotorControl`.

MotorControl message type has three fields:

```
float32 l_speed
float32 r_speed
bool slp
```

To view messages published on this topic, run:

`rostopic echo /motor_control`

To manually set the speed of the motors to go forward at 50% duty cycle, run:

`rostopic pub /motor_control motor_control/MotorControl -1 -- '{l_speed: 50, r_speed: 50, slp: False}'`


## Ultrasonic

Ultrasonic node publishes on topics `/uc_range`, `/ul_range`, and `/ur_range`. Range is published as an integer, representing the range in millimetres from the sensor. (At some point we will need to offset this by the distance from the sensor to the edge of the robot.)
