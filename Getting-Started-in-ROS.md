You can either create a standalone executable for accessing the VI-Sensor or you can stream the VI-Sensor output to [ROS (Robotic Operating System)](www.ros.org) using the corresponding ROS-frontend. For the standalone interface, refer to [this](../Interfacing-the-Sensor-From-OpenCV) section.

You can download the low-level driver from this [Github repo](https://github.com/ethz-asl/libvisensor) into your catkin workspace (for information on how to set up your catkin workspace, please refer to this tutorial). Equivantly, download the ROS front end from [here](https://github.com/ethz-asl/visensor_node):

```shell
#making sure you have all the necessary dependencies
sudo apt-get install libeigen3-dev libboost-dev libopencv-dev
#change directory into catkin folder
cd ~/<CATKIN_WS>/src
#checkout low-level driver
git clone https://github.com/ethz-asl/libvisensor.git
#checkout ROS frontend
git clone https://github.com/ethz-asl/visensor_node.git
# make visensor
cd ..
catkin_make
# add the next line to the .bashrc
source ~/<CATKIN_WS>/devel/setup.bash
```
