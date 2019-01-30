Welcome to the CRUES wiki!

# Raspberry Pi issues

## Raspberry Pi login

Username `pi`, password `dapamaka`.


## Connect to Pi via SSH

Connect to the same WiFi network as the Pi. For the ad-hoc network, use SSID="MYNETWORK".

[Creating an ad-hoc network on the laptop](https://help.ubuntu.com/community/WifiDocs/Adhoc)

[Tutorial used](https://www.thepolyglotdeveloper.com/2017/02/connect-raspberry-pi-pi-zero-usb-ttl-serial-cable/)

Then run in console:

`ssh pi@192.168.1.3` for blinky, substitute last digit with 4 or 5 for other Pis.

Files can be copied with:

`scp path/to/file pi@blinky:path/to/destination` 

Add `-r` to copy directories.


## Connect to Pi with USB/TTL cable

This is a backup option for when connecting via SSH isn't possible, e.g. because the networks aren't configured correctly.

`sudo apt install screen`

`sudo screen /dev/ttyUSB0 115200`

Hit enter to reach login.


## ROS setup

ROS installation takes several hours as parts of it need to be built from source. If possible, use existing `.img` file.

`dd if=path/to/img of=/dev/SDCARD bs=4M status=progress`

To add the catkin workspace to the path, the setup script needs to be sourced on startup. This is done by adding the following line to the end of `~/.profile`:

`source ~/ros_catkin_ws/devel/setup.bash`

Roslaunch file that specifies which nodes to run lives in `robot/robot.launch`. To run the nodes:

`roslaunch robot robot.launch`


## Resources

[Raspberry Pi Zero pinout](https://pinout.xyz)


# Software dev

## Installation

Software is divided into `crues_pi` code with GPIO functionality and processing, and ROS wrappers which handle communication between scripts.

To install the `crues` Python library, copy the `setup.py` and the `crues` directory to `~/crues_pi` on the Raspberry Pi, and run `pip install -e .`.


## Deploying updates

The `deploy.sh` script should copy any updated files to the Raspberry Pi, including changes in the `crues` library and changes to the ROS packages in `ros_pkgs`. Add IP address of target device as argument. You may need to install sshpass first with `apt install sshpass`.


## ROS topics and messages

ROS topic for motor control is `/motor_control`. This should contain messages of type `motor_control/MotorControl`.

To view messages published on this topic, run:

`rostopic echo /motor_control`

To manually set the speed of the motors to go forward at 50% duty cycle, run:

`rostopic pub /motor_control motor_control/MotorControl -1 -- '{l_speed: 50, r_speed: 50, slp: False}'`
