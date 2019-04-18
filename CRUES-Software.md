CRUES software is divided into four packages:
* `crues_sensors` for interacting with hardware sensors
* `crues_actuators` for interacting with hardware actuators (motors and LEDs)
* `crues_comms` for communication with other robots
* `crues_control` for AI and control nodes

# Installation

Deploy code to the Pi by running the `crues_deploy` script with the robot names as parameters.  This may require installing sshpass with `sudo apt install sshpass`. To install dependencies, run `install.sh` in the RPi's home directory.

# ROS nodes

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

Ultrasonic node publishes on topics `/uc_range`, `/ul_range`, and `/ur_range`. Range is published as an float (Float32 message type), representing the range in metres from the sensor, offset by the distance of the sensor from the edge of the robot.


# Third-party libraries

## RPi.GPIO

Used to interface with Raspberry Pi GPIO. Documentation can be found [here](https://sourceforge.net/p/raspberry-gpio-python/wiki/BasicUsage/). After using pins, we need to call `GPIO.cleanup([pin_numbers])` as described [here](http://raspi.tv/2013/rpi-gpio-basics-3-how-to-exit-gpio-programs-cleanly-avoid-warnings-and-protect-your-pi). Only cleanup pins used by the current script to avoid conflicts with other nodes.
