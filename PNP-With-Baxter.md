This repository explains the code for running a basic table clearing task. Here the objects are marked by aruco markers. This can be used as a template code for including moveit in your code base, visualizing objects and the table in the scene using rviz and creating plans. 

The relevant rospackage that needs to be cloned and built up is available here - [https://github.com/SUCCESS-MURI/success_baxter_pnp](https://github.com/SUCCESS-MURI/success_baxter_pnp). The robot only uses its right hand, so the grippers on the right hand must be active. 

The external setup should look like the following - 


![baxter setup](https://raw.githubusercontent.com/SUCCESS-MURI/success_baxter_wiki/master/baxterpnp.jpg) 

## Start Kinect Stream
```
 roslaunch kinect2_bridge kinect2_bridge.launch
```

## Add Kinect To Baxter
```
rosrun tf static_transform_publisher 0.224 -0.154 1.002 1.50179632679 3.08059265359 0.451796326795 /reference/base /kinect2_link 10
```

## Run The Pick And Place Task
```
roslaunch run_baxter.launch 
```

## Demonstration