Welcome to the CRUES wiki!

# Raspberry Pi issues

## Raspberry Pi login

Username `pi`, password `dapamaka`.

## Connect to Pi with USB/TTL cable

`sudo apt install screen`

`sudo screen /dev/ttyUSB0 115200`

Hit enter to reach login.

Creating the network on the laptop: https://help.ubuntu.com/community/WifiDocs/Adhoc

Tutorial Used: https://www.thepolyglotdeveloper.com/2017/02/connect-raspberry-pi-pi-zero-usb-ttl-serial-cable/

## ROS setup

To add the catkin workspace to the path, the setup script needs to be sourced on startup. This is done by adding the following line to the end of `~/.profile`:

`source ~/ros_catkin_ws/devel/setup.bash`

Roslaunch file that specifies which nodes to run lives in `robot/robot.launch`. To run the nodes:

`roslaunch robot robot.launch`

## Resources

[Raspberry Pi Zero pinout](https://pinout.xyz)

# Software dev

Software is divided into `crues_pi` code with GPIO functionality and processing, and ROS wrappers which handle communication between scripts.

To install `crues_pi`, copy the `setup.py` and the `crues` directory to `~/crues_pi` on the Raspberry Pi, and run `pip install -e .`. After this, changes can be made by copying files within the `crues` directory.

Files can be copied with `scp path/to/file pi@blinky:path/to/destination`. Add `-r` to copy directories.


