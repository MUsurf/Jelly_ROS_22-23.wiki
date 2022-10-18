Intel Realsense cameras are have not been tested with VMs, so proceed on a VM at your own risk!

For more detailed information, please visit this page: https://github.com/IntelRealSense/realsense-ros

This guidance is for ROS 1 Noetic on Ubuntu 20.04. These instructions should not be used for Jetson installation! (Use this link for those instructions: https://github.com/IntelRealSense/librealsense/blob/master/doc/installation_jetson.md)

By the end of this guide you will be able to publish RGB and depth ROS topics, as well as IMU data, from a Realsense camera!

### Install Intel RealSense SDK 2.0

Make sure your system is up-to-date with the following command:

_sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade_

First we must build the SDK from source. First navigate in the terminal to your desired SDK installation location. Then use the following command to clone the SDK repo into your current directory:

_git clone https://github.com/IntelRealSense/librealsense.git_

Next, navigate in the terminal to the librealsense directory. Run the following commands to install core packages needed to build the SDK:

_sudo apt-get install git libssl-dev libusb-1.0-0-dev libudev-dev pkg-config libgtk-3-dev_

_sudo apt-get install libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev at_

While still in the librealsense directory, run the permissions script:

_./scripts/setup_udev_rules.sh_

Build/apply the patched kernel module:

_./scripts/patch-realsense-ubuntu-lts.sh_

Next, build the SDK:

cd CMake

_cmake ../ -DBUILD_EXAMPLES=true_

Recomplie and install librealsense binaries (yes this line was plagiarized)

_sudo make uninstall && make clean && make && sudo make install_

You should now be able to run "realsense_viewer" to verify the installation was a success!

### Install Intel RealSense ROS from Sources

Navigate to your catkin_ws/src directory, then download the RealSense ROS package:

_git clone https://github.com/IntelRealSense/realsense-ros.git_

Make sure you have the ddynamic_reconfigure package as well with this command, also while in the same src directory:

_git clone https://github.com/pal-robotics/ddynamic_reconfigure.git_

Use

_catkin_make_
_source devel/setup.bash_

to build your workspace. Done~ Run

_roslaunch realsense2_camera rs_camera.launch_

To check your installation. To change which topics are published (such as IMU based topics), go to /catkin_ws/src/realsense-ros/realsense2_camera/launch/rs_camera.launch

"enable_gyro" and "enable_accel" are particularly important, but feel free to play around with the settings!
