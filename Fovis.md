You can download the fovis framework in your ROS catkin folder by

```shell
cd ~/<CATKIN_WS>/src
git clone https://github.com/skybotix/fovis.git
git clone https://github.com/skybotix/libfovis.git
cd ..
catkin_make
```

This should hopefully build the fovis framework. Start the sensor driver with

```shell
rosrun visensor_node visensor_node
```

You can now run the framework with

```shell
roslaunch fovis_ros fovis_stereo.launch
```
Voila, you should now have a working VO framework running. You can check the feature correspondences with

```shell
rosrun image_view image_view image:=/stereo_odometer/features
```
Please note that displaying and rendering this videostream consumes considerable CPU load. If you want to run fovis with a considerably reduced CPU load (at the cost of sacrificing a bit of accuracy), you can remove the # from

```shell
#add_definitions( -DUSE_FAST_SETTINGS )
```
in the CMakeLists.txt in the libfovis directory. On an Intel i7, this will reduce the CPU load for a single core from approximately 35% to less than 20%. For more info on how to tune the gains, please refer to the [fovis paper](http://people.csail.mit.edu/albert/pubs/2011-huang-isrr.pdf).

Please note that the FOVIS framework only runs on x86 platforms as this implementation requires SSE2 functionality.