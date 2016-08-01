# **How to install ROSAria on Ubuntu?**

1. Make sure you already installed ROS on your PC.

2. Make sure you have created Catkin Workspace.

3. Download ROSAria source code from repository:  
cd ~/catkin_ws/src  
git clone https://github.com/amor-ros-pkg/rosaria.git

4. Download Aria installation file: libaria_2.9.0+ubuntu12+gcc4.6_amd64.deb
from here:  
http://robots.mobilerobots.com/wiki/Aria#Download_Aria

5. Install ARIA package by opening it with Software Install.

6. Recompiling ARIA (because of difference between Ubuntu 12.04 and 16.04):  
  cd /usr/local/Aria  
  make clean  
  make -j4  

7. Build ROSAria: 
cd ~/catkin_ws  
catkin_make --force-cmake  

8. Run roscore:  
roscore 

9. Run the ROSAria node :  
a) Source the catkin setup:   
cd ~/catkin_ws  
. devel/setup.bash  
b) Export your IP adress by export  
ROS_IP=xx.x.xxx.xx  
use your WiFi IP if you use wireless connetion.  
c) Start ROSAria node in new Terminal tab (Ctrl+Shift+T) with:  
rosrun rosaria RosAria  
d) Try basic ROSAria command:  
rostopic pub -1 /RosAria/cmd_vel geometry_msgs/Twist '[0.1, 0.0, 0.0]' '[0.0, 0.0, 0.0]'  


## **How to install other ROS related packages?**

1. Install arm-ros-config (**urdf, launch files for MobileRobots):  
a) Be sure to have already installed ROS and set up catkin workspace,  
b) Install  arm-ros-config:  
cd ~/catkin_ws/src  
git clone https://github.com/MobileRobots/amr-ros-config.git  
b) Recompile catkin workspace and source files:  
cd ~/catkin_ws  
catkin_make  
source devel/setup.bash  

2. Install MobileSim:  
a) Go to http://robots.mobilerobots.com/wiki/MobileSim,  
b) Download MobileSim 0.7.5 - Ubuntu 12.04.2 (precise) or later, 32-bit i386 architecture,  
c) Install MobileSim with Software Install.  

3.  How to use MobileSim:  
a) Open new new Terminal tab and run:  
MobileSim  
b) Load map, you may find it in ~/catkin_ws/src/rosaria/local/MobileSim,  
c) Chose amigobot as your robot model,  
d) Click on Load Map button,  
e) Navigate in MobileSim with Ctrl+LMB,  
f)  Check options for Show Trials and Export in top list menu.  
g) Run roscore in new Terminal tab:  
roscore  
e) Run RosAria (or any other program) in new Terminal tab:  
rosrun rosaria RosAria _port:=localhost:8101  


4. (optional) Install Demo Client (to learn basic ROSAria commands):  
a) Be sure to have already installed ROS and set up catkin workspace,  
b) Download ROSAria Client from repository:  
cd ~/catkin_ws  
git clone https://github.com/pengtang/rosaria_client.git  
c) Install Demo Client:  
cd ~/catkin_ws  
catkin_make  
source devel/setup.bash  
d) Run roscore in new Terminal tab:  
roscore  
e) Run program with:  
roslaunch rosaria_client rosaria_client_launcher.launch  





