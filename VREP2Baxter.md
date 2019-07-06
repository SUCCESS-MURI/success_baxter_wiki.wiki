This page covers the steps to allow baxter to -

 - create data to learn Situational Self-Confidence Models from. 
 - create feature representations in the form of a scene graph. 

## Start Simulator
 - Start V-REP (Important to have baxter enabled at this point, - requires roscore running) Look for the following in the opening log - ```Plugin 'RosInterface': loading...
Plugin 'RosInterface': warning: replaced variable 'simROS'
Plugin 'RosInterface': load succeeded.```
 - Open Scene 'ClutterV1.0'

## Capture The Workspace
Start Kinect V2 - 
```
roslaunch kinect2_bridge kinect2_bridge.launch
```

```
rosrun tf static_transform_publisher 0.224 -0.154 1.002 1.50179632679 3.08059265359 0.451796326795 /reference/base /kinect2_link 10
```

## Create Dataset

## 
