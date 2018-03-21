# Parameter files (WIP)

This page provides a sample parameter file for MSF with detailed description of the meaning of the parameters. In addition it gives heuristics on how to choose them where possible. A sample parameter file can be found in the repository (https://github.com/ethz-asl/ethzasl_msf/tree/feature/fault_tolerant_fusion/msf_updates/params/sample_params). For an introduction on how to run MSF refer to the [[Setup for GPS and ROVIO]] page.

## MSF Core Parameters

These parameters belong to the main MSF programm and not to a specific sensor and are necessary independent of the sensors in use.
* scale_init:  Here a scaling factor can be defined. I found this to be (almost) always 1, i.e. no scaling.
* core/data_playback: This boolean variable should be set True if you are running the system from a ROSbag and False otherwise. Note that when using a ROSbag you need to set the ROS parameter to use simulation time to true: "roscore set /use_sim_time True". In addition you should play your ROSbag using the "--clock" option.
* core/fixed_bias: This is a boolean variable as well. When set to True the IMU bias can not be adapted online by MSF. In general setting this to False is a good idea unless you are very confident in your biases and certain they won't change during runtime.
* core IMU parameters: Theser parameters are specific to the IMU used as MSF's IMU. Note that there might be multiple IMU's but only one should be mapped to MSF's IMU intput. The 4 parameters to be set are: core/core_noise_acc, core/core_noise_accbias, core/core_noise_gyr, core/core_noise_gyrbias

## MSF single sensor Settings

These parameters belong to a single sensor of MSF. They only need to be set for sensors in use and might vary slightly depending on the sensor in use. For simplicity I will only list the parameters once, where sensortype should be replaced by the appropriate name (i.e. sensortype/init/q_ic should be replaced by pose_sensor/init/q_ic for a pose sensor. For pose and position sensor all necessary parameters are listed in the sample parameter file.
* Transformation parameters: This values define the transformation between the measurement point of the respective sensor and the drone IMU and have to be computed/estimated a priori. For pose measurement this is a 6 DOF transform and for position a 3 DOF transform. The corresponding parameters are: sensortype/init/q_ic/x, sensortype/init/q_ic/y, sensortype/init/q_ic/z, sensortype/init/q_ic/w, sensortype/init/p_ic/x, sensortype/init/p_ic/y, sensortype/init/p_ic/z
* sensortype/type_absolute_measurements: This boolean parameter defines wether the measurements of the sensor are given as absolute measurements or relative to its last measurement.
* sensortype/type_use_fixed_covariance: This boolean parameter defines wether MSF should use a fixed covariance (True) or the covariance provided by the sensor (False). This has to be set to True if the sensor does not provide a covariance measurement. (I did not test this feature so I cant argue about its performance)
* sensortype/type_measurement_world_sensor: This parameter is boolean as well. It selects if the sensor measures its position w.r.t. the world (true, e.g. Vicon, Rovio) or the position of the world coordinate system w.r.t. the sensor (false, e.g. ethzasl_ptam)

### Stability features
These features are, as their name says, generally to use as a tradeoff between stability on precision. By default they are all set to False, but should be taken into consideration unless you are very certain about the behavior of your system.
* Outlier rejection: There are two parameters used for outlier rejection. The first sensortype/enable_mah_outlier_rejection is boolean and simply enables the feature when set to True.
