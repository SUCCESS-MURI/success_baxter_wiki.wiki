To calibrate a specific baxter camera, you must turn it on explicitly. It must be noted that only 2 of baxter cameras can be on at a particular time.

## Turning On A Baxter Camera

Use this repository for turning on a specific baxter camera - [link](https://github.com/SUCCESS-MURI/success_baxter_tools). The following line ensures that the requested camera gets turned - 

```
rosrun success_baxter_tools camera_controller.py left_hand_camera
```

## Starting ROS Mono Camera Calibration

I use this repository for camera calibration - [link](https://github.com/SUCCESS-MURI/success_baxter_camera_calibration). The package can be run as follows - 

```
roslaunch success_baxter_camera_calibration calibrate.launch camera:=left_hand_camera image_topic:="/cameras/left_hand_camera/image"
```

Print the board named *''* present in this repository on an 11x17 inches sheet paper. The checkerboard pattern was 4x4 with square size set to 0.054m. 

The generated configuration file needs to published in a certain format on a specific baxter camera_info topic. There is no other explicit way. The repository linked above also has a publishing code - 

```
roslaunch success_baxter_camera_calibration cam_info_pub.launch pub_topic:="/cameras/left_hand_camera/camera_info" file_path:=<config file path>
```

**Important Note**: Calibrating the baxter head camera requires a much larger board than the one available in this repository or else it is very difficult to calibrate it. I used the left-hand camera instead. 