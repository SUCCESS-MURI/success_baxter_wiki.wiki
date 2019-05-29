# Setting Up Kinect v2 on Ubuntu

To run Kinect v2 on Ubuntu we need freenect2 i.e. libfreenect2 to provide the kinect driver interface and pylibfreenect2 to use it in python. The instructions to install libfreenect2 can be found here - [link](https://github.com/OpenKinect/libfreenect2/blob/master/README.md#linux). The commands to be followed after cloning the repository are as follows - 

```
cd libfreenect2
mkdir build
cd build
cmake .. -DENABLE_CXX11=ON -DENABLE_OPENCL=ON -DENABLE_OPENGL=ON -DBUILD_OPENNI2_DRIVER=ON -DCMAKE_INSTALL_PREFIX=~/freenect2 -DCMAKE_VERBOSE_MAKEFILE=ON
make -j4
make install
```

Additionally, there maybe some issues in finding the compiled libraries after the build if there is some discrepancy in the steps. Making sure that they are sourced correctly and available in the environment will solve the issue. You can add the following to the *~/.bashrc* - 

```
export LD_LIBRARY_PATH=~/freenect2/lib:$LD_LIBRARY_PATH
```

Alternatively, the .so files present in *~/freenect2/lib* can be copied to */usr/local/lib*. Similarly, the libfreenect2 folder in *~/freenect2/include/* can be copied to */usr/local/include*. 

A test script to detect an aruco board using a kinect is available in this repository as *test_aruco_kinect.py*. This will require opencv and pylibfreenect2 -

```
pip3 install pylibfreenect2
pip3 install opencv-python
pip3 install opencv-contrib-python
python3 test_aruco_kinect.py

``` 

The board present in this repository 'board_aruco_57_66_1000.png' can be printed on a 11x17 inch sheet. The dictionary used is 6x6_1000.

**Other Issues**:

 - Checking out this for kinect USB connection issues - [link](https://github.com/OpenKinect/libfreenect2/wiki/Troubleshooting)
 - If Protonect test is not working check that you compiled libfreenect2 with the OpenGL flag. Additionally look at this issue - [link](https://github.com/OpenKinect/libfreenect2/issues/1037) which makes the following edits in viewer.cpp ```glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);```. 

# Calibrating Kinect - Intrinsic Parameters

To calibrate the kinect camera, print the board present in this repository 'chess5x7x0.03.pdf' on an A4 size sheet. We use code from the repository [IAI_Kinect](https://github.com/SUCCESS-MURI/iai_kinect2) for integrating kinect to the ros framework using *[kinect2_bridge](https://github.com/SUCCESS-MURI/iai_kinect2/tree/master/kinect2_bridge)* and calibrate the camera using *[kinect2_calibration](https://github.com/SUCCESS-MURI/iai_kinect2/tree/master/kinect2_calibration)*.

```
rosrun kinect2_bridge kinect2_bridge _fps_limit:=2
mkdir ~/kinect_cal_data; cd ~/kinect_cal_data
rosrun kinect2_calibration kinect2_calibration chess5x7x0.03 record color
rosrun kinect2_calibration kinect2_calibration chess5x7x0.03 record ir
rosrun kinect2_calibration kinect2_calibration chess5x7x0.03 calibrate ir
rosrun kinect2_calibration kinect2_calibration chess5x7x0.03 calibrate color
rosrun kinect2_calibration kinect2_calibration chess5x7x0.03 record sync
rosrun kinect2_calibration kinect2_calibration chess5x7x0.03 calibrate sync
rosrun kinect2_calibration kinect2_calibration chess5x7x0.03 calibrate depth
roscd kinect2_bridge/data
mkdir 503308242542 # this is the device id of the kinect which can be found on running the kinect bridge or protonect
cp ~/kinect_cal_data/*.yaml .
cd 503308242542/
cp ~/kinect_cal_data/calib_*.yaml .

```
