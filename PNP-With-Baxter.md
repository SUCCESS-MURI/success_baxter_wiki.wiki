This repository explains the code for running a basic table clearing task. Here the objects are marked by aruco markers. This can be used as a template code for including moveit in your code base, visualizing objects and the table in the scene using rviz and creating plans. The external setup should look like the following - 


![baxter setup](https://raw.githubusercontent.com/SUCCESS-MURI/success_baxter_wiki/master/baxterpnp.jpg) 


 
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
rosrun tf static_transform_publisher 0.224 -0.154 1.002 1.50179632679 3.08059265359 0.451796326795 /reference/base /kinect2_link 10
```


```
rosrun ik MAIN.py
```