**Note**: Do not use the Baxter Head Camera for this calibration. More details [here](https://groups.google.com/a/rethinkrobotics.com/forum/#!topic/brr-users/bMaCqoMOSAc).    

# Setting Up

Print [this aruco board](https://github.com/SUCCESS-MURI/success_baxter_wiki/blob/master/table_8_9_10.png) on an 11x17 sheet. Measure the size of each marker carefully and change the values accordingly in 'baxter_kinect_calibration/bundles/table_8_9_10.xml' and 'baxter_kinect_calibration/launch/baxter_bundle_calibrate.launch' in line - 

```
<arg name="marker_size" default="6.0" />
```

The current files are correct for marker width of 6cm. 

 - Enable Baxter (*workdir, baxteron, roson*)
 - Remove the gripper from the hand  being used for calibration and setup the environment as follows - 

![baxter setup](https://raw.githubusercontent.com/SUCCESS-MURI/success_baxter_wiki/master/baxtercalibsetup.jpg) 

# Starting Cameras
Now you need to start both the cameras - Baxter's Hand Camera and the Kinect Camera:

## Starting Baxter's Hand Camera

If you followed the baxter environment setup procedure correctly, you can directly use the success_baxter_tools package to start the camera of your choice, in our case - left hand camera. 

```
rosrun success_baxter_tools camera_controller.py left_hand_camera
```

## Starting Kinect's Camera

 - Make sure your Kinect is calibrated and the calibration file is present in '' under a folder named after your Kinect's device ID. It should look something like this - 

 - Check that the "publish_tf" argument is set to True in 'iai_kinect2/kinect2_bridge/launch/kinect2_bridge.launch'. If you clone the repository from the SUCCESS-MURI fork this should be set correctly already.

```
<arg name="publish_tf" default="true"/>

``` 
 - Start the Kinect Bridge and you are done. 
```
roslaunch kinect2_bridge kinect2_bridge.launch
```
 - On running ``` rostopic list | grep kinect2 ``` you should see the following - 
```
/kinect2/bond
/kinect2/hd/camera_info
/kinect2/hd/image_color
/kinect2/hd/image_color/compressed
/kinect2/hd/image_color_rect
/kinect2/hd/image_color_rect/compressed
/kinect2/hd/image_depth_rect
/kinect2/hd/image_depth_rect/compressed
/kinect2/hd/image_mono
/kinect2/hd/image_mono/compressed
/kinect2/hd/image_mono_rect
/kinect2/hd/image_mono_rect/compressed
/kinect2/hd/points
/kinect2/qhd/camera_info
/kinect2/qhd/image_color
/kinect2/qhd/image_color/compressed
/kinect2/qhd/image_color_rect
/kinect2/qhd/image_color_rect/compressed
/kinect2/qhd/image_depth_rect
/kinect2/qhd/image_depth_rect/compressed
/kinect2/qhd/image_mono
/kinect2/qhd/image_mono/compressed
/kinect2/qhd/image_mono_rect
/kinect2/qhd/image_mono_rect/compressed
/kinect2/qhd/points
/kinect2/sd/camera_info
/kinect2/sd/image_color_rect
/kinect2/sd/image_color_rect/compressed
/kinect2/sd/image_depth
/kinect2/sd/image_depth/compressed
/kinect2/sd/image_depth_rect
/kinect2/sd/image_depth_rect/compressed
/kinect2/sd/image_ir
/kinect2/sd/image_ir/compressed
/kinect2/sd/image_ir_rect
/kinect2/sd/image_ir_rect/compressed
/kinect2/sd/points
```

# Obtaining the Static Transform
Now we will use the baxter_kinect_calibration package from the baxter_h2r_packages cloned and built during the environment setup. The code starts both the kinect and detects 
```
roslaunch baxter_kinect_calibration baxter_bundle_calibrate.launch 
```
Make sure that the launch file has the correct topics listed in the arguments. If you use the SUCCESS_MURI clone, this should already be set. 
```
<arg name="kinect_image_topic" default="/kinect2/hd/points" />
<arg name="kinect_info_topic" default="/kinect2/hd/camera_info" />		
<arg name="kinect_base_frame" default="/kinect2_link" />

<arg name="calibrated_image_topic" default="/cameras/left_hand_camera/image" />
<arg name="calibrated_info_topic" default="/cameras/left_hand_camera/camera_info" />		
<arg name="calibrated_frame" default="/left_hand_camera" />

<arg name="output_frame" default="/world" />
<arg name="median_filter_size" default="10" />

<arg name="calibration_bundle" default="$(find baxter_kinect_calibration)/bundles/table_8_9_10.xml" />
```

To view this transform run the following command in a new terminal - 
```
rosrun tf tf_echo /reference/base /kinect2_link

# Expected Output:

At time 1557208373.500
- Translation: [0.118 -0.135 0.903]
- Rotation: in Quaternion [-0.017, 0.524, -0.002, 0.852]
            in RPY (radian) [-0.067, 1.103, -0.045]
            in RPY (degree) [-3.864, 63.181, -2.591]

```

# Publishing The Static Transform
Use the script provided in this repository 'correct_kinect_transform' to generate the static transform publishing command as follows - 
```
python correct_kinect_transform.py --trans 0.118 -0.135 0.903 --euler -0.067 1.103 -0.045

# Expected Output:
There you go -
rosrun tf static_transform_publisher 0.118 -0.135 0.903 1.63779632679 3.18659265359 0.467796326795 /reference/base /kinect2_link 10
```

Just copy paste the output in a new terminal and you will be publishing the required transform at a frequency of 10 Hz. 

# RViz For Debugging
Run rviz - 
```
rosrun rviz rviz
```
For good debugging display the following - 

 - the image from the kinect's camera
 - the image from baxter's left hand camera
 - the robot model
 - the tf tree with transforms of kinect2_link, head_camera, ar_marker_8 and left_hand
 - optional - the point cloud from kinect

Example: 

![baxter setup](https://raw.githubusercontent.com/SUCCESS-MURI/success_baxter_wiki/master/calibrationdemo.png) 
