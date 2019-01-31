# Installation

Software is divided into `crues_pi` code with GPIO functionality and processing, and ROS wrappers which handle communication between scripts.

To install the `crues` Python library, copy the `setup.py` and the `crues` directory to `~/crues_pi` on the Raspberry Pi, and run `pip install -e .`.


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
