**Note:** This code requires access to at least a 4GB free GPU.
![pose](https://raw.githubusercontent.com/SUCCESS-MURI/success_baxter_wiki/master/pose.png)

## Setting Up DOPE
The instructions to clone and setup the repository are pretty straight forwards as shown [here](https://github.com/SUCCESS-MURI/Deep_Object_Pose). Setting the items you wan the algorithm to track can be done in the config yaml - 

```
topic_camera: "/kinect2/qhd/image_color"
#topic_camera: "/dope/webcam_rgb_raw"
topic_publishing: "dope"
frame_id: "/dope"

# Comment any of these lines to prevent detection / pose estimation of that object
weights: {
    "cracker":"cracker_60.pth", 
    # "gelatin":"gelatin_60.pth",
    # "meat":"meat_20.pth", 
    "mustard":"mustard_60.pth", 
    "soup":"soup_60.pth", 
    "sugar":"sugar_60.pth"
}
```

## Adding Kinect Intrinsic Matrix
The GPU on the laptop cannot handle HD 1920x1080 images so we need to use QHD 960x540 images instead. Changing the image dimensions changes the internal parameters. These can be obtained by running the following command - 

```
roslaunch kinect2_bridge kinect2_bridge.launch
rostopic echo /kinect2/qhd/camera_info

# Expected Output:
    secs: 1559582769
    nsecs:  86734381
  frame_id: "kinect2_rgb_optical_frame"
height: 540
width: 960
distortion_model: "plumb_bob"
D: [0.06112711363195253, -0.05634706550942006, 0.0173595512635805, 0.004975184139875433, 0.015321778297730322]
K: [530.3138914011687, 0.0, 475.24721009362077, 0.0, 531.3469417934168, 288.82021812311797, 0.0, 0.0, 1.0]
R: [1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0]
P: [530.3138914011687, 0.0, 475.24721009362077, 0.0, 0.0, 531.3469417934168, 288.82021812311797, 0.0, 0.0, 0.0, 1.0, 0.0]
binning_x: 0
binning_y: 0
roi: 
  x_offset: 0
  y_offset: 0
  height: 0
  width: 0
  do_rectify: False
---
```

Changes need to be made in the file ```ros_ws/baxter_dev/src/dope/config/config_pose.yaml``` as follows:

```
camera_settings: {
    "name": "kinect",
    "width": 960,
    "height": 540,
    "fx": 530,
    "fy": 530,
    "cx": 480,
    "cy": 270
}
```

## Debugging With rviz

A good verification test that everything is running fine is to plot the following in rviz - 

 - Baxter Model
 - /dope/pose_[obj_name]      # timestamped pose of object
 - /dope/rgb_points           # RGB images with detected cuboids overlaid

![dopepose](https://raw.githubusercontent.com/SUCCESS-MURI/success_baxter_wiki/master/dopepose.png)