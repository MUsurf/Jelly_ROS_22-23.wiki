Intel Realsense cameras are have not been tested with VMs, so proceed on a VM at your own risk!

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

_cmake ../ -DBUILD_EXAMPLES=true_

Recomplie and install librealsense binaries (yes this line was plagiarized)

_sudo make uninstall && make clean && make && sudo make install_

You should now be able to run "realsense_viewer" to verify the installation was a success!


