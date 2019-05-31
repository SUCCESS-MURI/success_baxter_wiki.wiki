**Note**: Do not use the Baxter Head Camera for this calibration. More details [here](https://groups.google.com/a/rethinkrobotics.com/forum/#!topic/brr-users/bMaCqoMOSAc).    

# Setting Up

Print [this aruco board](https://github.com/SUCCESS-MURI/success_baxter_wiki/blob/master/table_8_9_10.png) on an 11x17 sheet. Measure the size of each marker carefully and change the values accordingly in 'baxter_kinect_calibration/bundles/table_8_9_10.xml' and 'baxter_kinect_calibration/launch/baxter_bundle_calibrate.launch' in line - 

```
	<arg name="marker_size" default="6.0" />

```

The current files are correct for marker width of 6cm. 

 - Enable Baxter (workdir, baxteron, roson)
 - Remove the gripper from the hand  being used for calibration and setup the environment as follows - 

![baxter setup](/baxtercalibsetup.jpg) 


# Starting Cameras

# RViz For Debugging

# Publishing The Static Transform

