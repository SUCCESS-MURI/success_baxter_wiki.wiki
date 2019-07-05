This wiki is meant to condense some notes on specific Baxter quirks and pointers that make thing smoother to work with. Currently it captures the following topics - 

- [Calibrating Baxter Cameras](https://github.com/SUCCESS-MURI/success_baxter_wiki/wiki/Baxter-Camera-Calibration)
- [Calibrating a Kinect](https://github.com/SUCCESS-MURI/success_baxter_wiki/wiki/Kinect-Camera-Calibration)
- [Adding Kinect to Baxter and {computing + broadcasting} the static transform](https://github.com/SUCCESS-MURI/success_baxter_wiki/wiki/Baxter-Kinect-Calibration) 
- [Setting up DOPE object detection](https://github.com/SUCCESS-MURI/success_baxter_wiki/wiki/DOPE-Setup)
- [Running a basic pick-and-place task using MoveIt](https://github.com/SUCCESS-MURI/success_baxter_wiki/wiki/PNP-With-Baxter)
- Creating a grasp server
- Recreating scene in V-REP to run simulations (objects and plans)

It is *assumed* that you have followed the lab baxter workspace setup protocol ([link](https://github.com/CMU-ARM/Lab-Wiki/wiki/Setting-up-Baxter-Environment)) and have your baxter workspace and environment set. As a reference, my workspace looks like the following - 

```
~/baxter/ros_ws
 - baxter_base
 - baxter_dep
 - baxter_dev
```

The documentation uses the following aliases and short-hands that are set in .bashrc:

```
alias roson='source ~/baxter/ros_ws/baxter_dev/devel/setup.bash'
alias baxteron='bash ~/baxter/ros_ws/baxter_dev/baxter.sh b2'
alias workdir='cd ~/baxter/ros_ws/baxter_dev'
```

Also assume that a python venv is set for all python package installations - 

```
source ~/muri_env/bin/activate
```

The general steps to get everything rolling in a new terminal window - **workdir, baxteron, roson**.


