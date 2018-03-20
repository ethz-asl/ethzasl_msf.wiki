# Setup for GPS and ROVIO (WIP)
This page provides a (very) simple guideline on how to run MSF using GPS position input and ROVIO pose input. For a general tutorial on MSF refer to its ROS wiki page (http://wiki.ros.org/ethzasl%20sensor%20fusion/Tutorials/Introductory%20Tutorial%20for%20Multi-Sensor%20Fusion%20Framework)


## Prerequisits
The following instructions assume that you have a catkin workspace with compiled ROVIO and MSF. In addition you need ROS installed on your system. The setup as below is tested for ROS kinetic. Instructions for setting up the work space as well as installing ROS can be found at the MAV tools wiki (https://github.com/ethz-asl/mav_tools/wiki). For a detailed description of ROVIO please refer to its wiki (https://github.com/ethz-asl/rovio/wiki).

## Setup and Configuration files
add description of launch and config files here
For a detailed description of the parameters and features of MSF see [[Parameter files]]

## Running the System
Things marked in "[]" are only for testing purposes and are not required for the system to run
In "<>" are commands to type in console. Note that most commands have to be executed in a separate Console
since they are required to run.
1) Get enough Console Tabs :-)
2) Start a roscore service <roscore>
3) Tell ros to use simulation time <rosparam set /use_sim_time true>
4) Start playback of your rosbag file USE --clock option <rosbag play /path_to_your_rosbag --clock --pause>
5) Start MSF, Rovio and other nodes needed using a launch file. You can find a sample launch file under msf_updates/launch/sample_launch.launch <roslaunch msf_updates your_launchfile.launch
6) Unpause your rosbag playback (using "space") until MSF recieved at least one measurement from each sensor (it will generate an output once it did) and pause playback again
7) Start the dynamic reconfigure server and use the "init" service call <rosrun rqt_reconfigure rqt_reconfigure> in the window that opens go to your_sensor_name->position_pose_sensor and click on core_init_filter
[8) the msf_plotting_utility git (git@gitlab.ethz.ch:huberya/msf_plotting_utility.git) provides some plotting utility for results. To record a rosbag that can be used for the provided python scripts
use the record_all bash script <./record_all>]
[9) To plot topics while running use rqt_plot and subscribe to the topics <rosrun rqt_plot rqt_plot]
10) Unpause the rosbag playback. Now the system should run
