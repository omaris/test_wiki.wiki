You can create your own applications without ROS by linking it to the low-level sensor driver library. Check out the sensor library

```
git clone https://github.com/ethz-asl/libvisensor.git
```

Make sure that you installed all necessary Ubuntu packages

```
sudo apt-get install libeigen3-dev libboost-dev
```

Build the package and install it system-wide.

```
cd libvisensor
./install_libvisensor
```
In case you don't want to install the library system-wide, you can also simply build it using

```
cd libvisensor
mkdir build
cd build
cmake ..
make
```
In this case, you have to ensure that your applications can find the library files and headers.

To see sample (stand-alone) projects, please refer to our [standalone application github repo](https://github.com/skybotix/visensor_sample_applications).

For now, this repo contains two sample standalone applications for the VI-Sensor:

* **vi_sensor_interface**: A very basic interface to the VI-Sensor. Receives images and IMU messages and displays it using openCV. A tutorial discussing the example can be found [here](Tutorial-Reading-VI-Data)
* **vi_sensor_stereo_block_matcher**: Applies rectification to Vi-Sensor images and subsequently computes the disparity image using standard openCV block matcher. Intrinsic & extrinsic calibration parameters for rectification are downloaded from VI-Sensor. A tutorial discussing the example can be found [here](Tutorial-Dense-Reconstruction)

 # checkout sample applications
```
 git clone https://github.com/skybotix/visensor_sample_applications
 # build one
 cd vi_sensor_interface
 mkdir build
 cd build
 cmake ..
 make
```
If the sensor is connected, you can start the application

```
 ../bin/visensor_interface
```
and you should now see both image streams displayed. The block matcher stand-alone application is also a CMake project and can be compiled accordingly.