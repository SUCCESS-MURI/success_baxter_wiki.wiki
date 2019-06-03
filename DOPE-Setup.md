**Note:** This code requires access to at least a 4GB free GPU.
![pose](https://raw.githubusercontent.com/SUCCESS-MURI/success_baxter_wiki/master/pose.png)


## Adding Kinect Intrinsic Matrix
The GPU on the laptop cannot handle HD 1920x1080 images so we need to use QD 960x540 images instead. Changing the image dimensions changes the internal parameters. These can be obtained by running the following command - 

```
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
![dopepose](https://raw.githubusercontent.com/SUCCESS-MURI/success_baxter_wiki/master/dopepose.png)