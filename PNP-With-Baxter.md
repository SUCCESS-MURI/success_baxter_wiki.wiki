This repository explains the code for running a basic table clearing task. Here the objects are marked by aruco markers. This can be used as a template code for including moveit in your code base, visualizing objects and the table in the scene using rviz and creating plans. 

The relevant rospackage that needs to be cloned and built up is available here - [https://github.com/SUCCESS-MURI/success_baxter_pnp](https://github.com/SUCCESS-MURI/success_baxter_pnp). The robot only uses its right hand, so the grippers on the right hand must be active. 

The external setup should look like the following - 


![baxter setup](https://raw.githubusercontent.com/SUCCESS-MURI/success_baxter_wiki/master/baxterpnp.jpg) 

## Usage
***Note***: You must add the kinect frame static transform obtained from earlier calibration to `kinect.launch` within the repo in order for PnP to work.

After attaching the Apriltags (there is a file containing tags in the repo) to objects and placing the objects in view of the kinect, launch the apriltag detection pipeline:
```
roslaunch success_baxter_pnp tag_detect.launch
```

Then, to pick and place, run:
```
rosrun success_baxter_pnp pick_up_tag.py
```