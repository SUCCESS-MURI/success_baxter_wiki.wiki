```
roslaunch ik move_group.launch 
roslaunch baxter_moveit_config baxter_grippers.launch 
```

```
 roslaunch kinect2_bridge kinect2_bridge.launch
```

```
roslaunch ar_track_alvar baxter_indiv.launch 
```

```
rosrun baxter_interface joint_trajectory_action_server.py 
```

```
rosrun ik publishMarkersInfo.py 
```

```
rostopic echo /ar_pose_marker 
```

```
rosrun tf static_transform_publisher 0.118 -0.135 0.903 1.63779632679 3.18659265359 0.467796326795 /reference/base /kinect2_link 10
```


```
rosrun ik MAIN.py
```