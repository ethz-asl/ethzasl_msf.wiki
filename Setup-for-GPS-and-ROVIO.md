# Setup for GPS and ROVIO
This page provides a (very) simple guideline on how to run MSF using GPS position input and ROVIO pose input. For a general tutorial on MSF refer to its ROS [wiki page](http://wiki.ros.org/ethzasl%20sensor%20fusion/Tutorials/Introductory%20Tutorial%20for%20Multi-Sensor%20Fusion%20Framework)


## Prerequisits
The following instructions assume that you have a catkin workspace with compiled ROVIO and MSF. In addition you need ROS installed on your system. The setup as below is tested for ROS kinetic. Instructions for setting up the work space as well as installing ROS can be found at the MAV tools [wiki](https://github.com/ethz-asl/mav_tools/wiki). For a detailed description of ROVIO please refer to its [wiki](https://github.com/ethz-asl/rovio/wiki).

## Launch and Configuration files
Before running the system make sure that your configuration and launch files are properly set up. The core MSF parameters are described on the [[Parameter files]] page. If you want to run the system including test codes their parameters are described on the [[Testcode parameters]] page.
An example for the launch file can be found on the [MSF repository](https://github.com/ethz-asl/ethzasl_msf/blob/feature/fault_tolerant_fusion/msf_updates/launch/sample_launch.launch). Make sure that each node has an indivdual name in its Namespace. In addition make sure to properly remap all inputs.
For a detailed description of the parameters and features of MSF see [[Parameter files]]

## Running the System
Things marked in "[]" are only for testing purposes and are not required for the system to run
In "<>" are commands to type in console. Note that most commands have to be executed in a separate Console
since they are required to run.
### Running from a ROS bag
1) Make sure all parameters are setup correctly, the code is compiled and the launch file is complete.
2) Start a roscore service <roscore>
3) Tell ros to use simulation time <rosparam set /use_sim_time true>
4) Start playback of your rosbag file USE --clock option <rosbag play /path_to_your_rosbag --clock --pause>
5) Switch into your catkin workspace and start MSF, Rovio and other nodes needed using a launch file. You can find a sample launch file [here] (https://github.com/ethz-asl/ethzasl_msf/blob/feature/fault_tolerant_fusion/msf_updates/launch/sample_launch.launch) <roslaunch msf_updates your_launchfile.launch
6) Unpause your rosbag playback (using "space") until MSF recieved at least one measurement from each sensor (it will generate an output once it did) and pause playback again
7) Start the dynamic reconfigure server and use the "init" service call <rosrun rqt_reconfigure rqt_reconfigure> in the window that opens go to your_sensor_name->position_pose_sensor and click on core_init_filter
[8) the [msf_plotting_utility repositiory](https://gitlab.ethz.ch/huberya/msf_plotting_utility.git) provides some plotting utility for results. To record a rosbag that can be used for the provided python scripts
use the record_all bash script <./record_all>]
[9) To plot topics while running use rqt_plot and subscribe to the topics <rosrun rqt_plot rqt_plot]
10) Unpause the rosbag playback. Now the system should run.

### Running on a real System
TODO