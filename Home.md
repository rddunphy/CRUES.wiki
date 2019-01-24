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

To start ROS:
`roscore`
