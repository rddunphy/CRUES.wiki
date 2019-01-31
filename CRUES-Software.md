# Installation

The software is divided into the `crues` python library with GPIO functionality and processing, and ROS packages which create the nodes and handle communication between nodes. These are essentially wrappers around functionality from the `crues` library.

To install the `crues` Python library, copy the `setup.py` and the `crues` directory to `~/crues_pi` on the Raspberry Pi (e.g. by running `deploy.sh`), cd into `~/crues_pi`, and run `pip install -e .`. Changes will then be applied automatically, so this only needs to be done once.


## Dependencies

The `crues` library requires `RPi.GPIO` (`pip install RPi.GPIO`) for interacting with the Raspberry Pi's GPIO pins.

The ROS packages require `rospy` and `std_msgs`, which should come installed with ROS.


# Deploying updates

The `deploy.sh` script should copy any modified files to the Raspberry Pi, including changes in the `crues` library and changes to the ROS packages in `ros_pkgs`. The script takes the IP address of the target device as an argument. You may need to install sshpass first with `sudo apt install sshpass`.


# ROS packages

Overview of ROS nodes and topics used as well as custom message types.


## Package structure

The following ROS packages are created in the catkin workspace:

* `robot`: This is an empty package used to launch the nodes contained in the other packages.
* `crues_sensors`: Hardware interface nodes for sensors.
* `crues_actuators`: Hardware interface nodes for motors and LEDs.
* `crues_comms`: Communication nodes.
* `crues_control`: Sensor fusion, SLAM, and control nodes.
* `crues_ai`: High-level AI nodes for path-planning and problem-solving.


## Motors

ROS topic for motor control is `/motor_control`. This should contain messages of type `crues_actuators/MotorControl`.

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

Ultrasonic node publishes on topics `/uc_range`, `/ul_range`, and `/ur_range`. Range is published as an integer (Int32 message type), representing the range in millimetres from the sensor. (At some point we will need to offset this by the distance from the sensor to the edge of the robot.)


# Third-party libraries

## RPi.GPIO

Used to interface with Raspberry Pi GPIO. Documentation can be found [here](https://sourceforge.net/p/raspberry-gpio-python/wiki/BasicUsage/). After using pins, we need to call `GPIO.cleanup()` as described [here](http://raspi.tv/2013/rpi-gpio-basics-3-how-to-exit-gpio-programs-cleanly-avoid-warnings-and-protect-your-pi).
