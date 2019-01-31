This page contains general information on setting up and using ROS for the project. For more details, see the [ROS Wiki](http://wiki.ros.org/Documentation), or this [cheat sheet](http://www.tedusar.eu/files/summerschool2013/ROScheatsheet.pdf) for a quick overview.

# ROS installation and setup

ROS installation takes several hours as parts of it need to be built from source. If possible, use existing `.img` file as described [[here|Raspberry-Pi-Setup#os]].

To add the catkin workspace to the path, the setup script needs to be sourced on startup. This is done by adding the following line to the end of `~/.profile`:

`source ~/ros_catkin_ws/devel/setup.bash`


# Using ROS

## Running ROS launcher

The roslaunch file that specifies which nodes to run lives in `robot/robot.launch`. To run the nodes:

`roslaunch robot robot.launch`


## Running ROS nodes

To manually run individual nodes nodes, first run:

`roscore`

Then, in a new [[Tmux|Raspberry-Pi-Setup#tmux]] pane:

`rosrun package-name node-name`


## Creating ROS packages and nodes

ROS nodes are created by scripts that live in `~/ros_catkin_ws/src/package_name/scripts`. If running the node results in an error about the file not being found, make sure the script is executable by running:

`chmod +x path/to/script.py`
