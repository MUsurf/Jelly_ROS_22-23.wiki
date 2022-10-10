First, you will need to set up an ethernet profile on both your computer and the Jetson. Both Jetsons should have this profile, but at the very least use this tutorial to set up the profile on your own computer:

https://askubuntu.com/questions/22835/how-to-network-two-ubuntu-computers-using-ethernet-without-a-router

Your IPv4 address should be 10.0.0.1, while the Jetson should be 10.0.0.2

Then, use the following example command to transfer files:

scp -r surf@10.0.0.2:/home/surf/catkin_ws/src/main  /home/{user}/Documents/rosbag/PoolTestRosbag

This will both log you into the Jetson and begin the transfer of files. You will need to know the location of the rosbag files but their file location should be the same as above. The second file location should be the destination for the rosbags.

The -r tag implies that you want all files transferred. This will also transfer code in the main package, but it can be deleted from your local machine after the transfer.

This post has more information about the transfer commands:

https://unix.stackexchange.com/questions/106480/how-to-copy-files-from-one-machine-to-another-using-ssh

