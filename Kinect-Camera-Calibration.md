# Setting Up Kinect v2 on Ubuntu

To run Kinect v2 on Ubuntu we need freenect2 i.e. libfreenect2 and also pylibfreenect2 to use it in python. The instructions to install libfreenect2 can be found here - [link](https://github.com/OpenKinect/libfreenect2/blob/master/README.md#linux). The commands I followed are as follows - 

```
cmake .. -DENABLE_CXX11=ON -DENABLE_OPENCL=ON -DENABLE_OPENGL=ON -DBUILD_OPENNI2_DRIVER=ON -DCMAKE_INSTALL_PREFIX=~/freenect2 -DCMAKE_VERBOSE_MAKEFILE=ON
make -j4
make install
```

Additionally, there maybe some issues in finding the compiled libraries after the build if there is some discrepancy in the steps. Making sure that they are sourced correctly and available in the environment will solve the issue. In my case I add the following to the *~/.bashrc* - 

```
export LD_LIBRARY_PATH=~/freenect2/lib:$LD_LIBRARY_PATH
```

Alternatively, the .so files present in *~/freenect2/lib* can be copied to */usr/local/lib*. Similarly the libfreenect2 folder in *~/freenect2/include/* can be copied to */usr/local/include*. 

A test script to detect an aruco board using a kinect is available in this repository as *test_aruco_kinect.py*. This will require opencv and pylibfreenect2 -

```
pip3 install pylibfreenect2
pip3 install opencv-python
pip3 install opencv-contrib-python
python3 test_aruco_kinect.py

``` 

The board present in this repository '' can be printed on a 11x17 inch sheet. 

**Other Issues**:

 - Checking out this for kinect USB connection issues - [link](https://github.com/OpenKinect/libfreenect2/wiki/Troubleshooting)
 - If Protonect test is not working check that you compiled libfreenect2 with the OpenGL flag. Additionally look at this issue - [link](https://github.com/OpenKinect/libfreenect2/issues/1037) which makes the following edits in viewer.cpp ```glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);```. 

# Calibrating Kinect - Intrinsic Parameters