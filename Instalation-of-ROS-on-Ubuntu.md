How to install ROS Kinetic on Ubuntu?

ROS Kinetic ONLY supports Wily (Ubuntu 15.10), Xenial (Ubuntu 16.04) and Jessie (Debian 8) for debian packages. This tutorial covers installation for Xenial.

1. Configure your Ubuntu repositories to allow "restricted," "universe," and "multiverse."  
Go to System Settings, then Software&Updates. Setup your computer to accept software from packages.ros.org.

2. Setup your sources.list. Open terminal and follow instructions found below:  
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

3. Set up your keys. Open terminal and follow instructions found below:  
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 0xB01FA116

4. Installation of ROS. Open terminal and follow instructions found below:  
a) Make sure your Debian package index is up-to-date:  
sudo apt-get update  
b) Desktop-full install:  
sudo apt-get install ros-kinetic-desktop-full  
c) Initialize rosdep:  
sudo rosdep init  
rosdep update  
d) Enviroment setup:  
source /opt/ros/kinetic/setup.bash  
e) Getting rosinstall  
sudo apt-get install python-rosinstall

5. Managin your enviroiment:  
a) Source new setup.*sh file:  
$ source /opt/ros/kinetic/setup.bash

6. Create ROS Workspace:  
a) Creating catkin workspace:  
$ mkdir -p ~/catkin_ws/src  
$ cd ~/catkin_ws/src  
$ catkin_init_workspace  
b) Build the workspace:  
$ cd ~/catkin_ws/  
$ catkin_make  
c) Source new setup.*sh file:  
$ source devel/setup.bash  
(optional) Enable source setup file automatically with:  
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc  
d) To make sure your workspace is properly overlayed by the setup script, make sure ROS_PACKAGE_PATH environment variable includes the directory you're in.  
Type:  
$ echo $ROS_PACKAGE_PATH  
It should return:  
/home/youruser/catkin_ws/src:/opt/ros/kinetic/share:/opt/ros/kinetic/stacks

