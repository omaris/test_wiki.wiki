The visensor node publishes a variety of messages. There is a time-synchronization scheme that estimates the clock offset and skew of the VI-Sensor time to the host PC time. The message timestamps are based on the VI-Sensor time which are transformed into host PC time using the corresponding clock offset and skew. As a consequence, communication delay between the host PC and the VI-Sensor does not affect the message timestamps.

## Published topics:

| topic                    | message type                         |  description                                                                     |
|--------------------------|--------------------------------------|----------------------------------------------------------------------------------|
| /camX/image_raw          | sensor_msgs::Imu                     | raw image of camera X                                                            |
| /camX/calibration        | visensor_msgs::visensor_calibration  | intrisic calibration of camera X & extrinsic calibration to IMU.                 |
| /camX/camera_info        | sensor_msgs::CameraInfo              | ROS-conformant camera info message used in image proc stack of ROS               |
| /imu0                    | sensor_msgs::Imu                     | Standard ROS IMU message containing gyroscope and accelerometer measurements.    |
| /custimu0                | visensor_msgs::visensor_imu          | Custom IMU message including gyro & accelerometer measurements as well as pressure, temperature and magnetometer measurements |
| /tf                      | tf::Transform                        | ROS TF Transform between camera X and IMU                                        | 
| /time_host               | visensor_msgs::visensor_time_host    | Publishes VI-Sensor time and Host-PC time for each camera image message          |


## Service calls:

| service topic           | message type                         | description      |
|-------------------------|--------------------------------------|------------------|
| /get_camera_calibration | visensor_msgs::visensor_calibration[]  | intrisic calibration of all cameras & extrinsic calibration to IMU. |


## Custom VI-Sensor messages

### visensor_calibration.msg

| name                    | message type                         |  description                                                                     |
|-------------------------|--------------------------------------|----------------------------------------------------------------------------------|
| cam_name                | string                               | Camera name which is used as base topic for publishing camera images             |
| T_CI                    | geometry_msgs/Pose                   | The pose maps a point expressed in the imu frame into the camera frame           |
| dist_model              | string                               | Name of the distortion model                                                     |
| dist_coeff              | float64[]                            | Distortion coefficients of the distortion model                                  |
| principal_point         | float64[]                            | Principal point in pixels                                                        |
| focal_length            | float64[]                            | Focal length in pixels                                                           |

### visensor_imu.msg
| name                    | message type                         |  description                                                                     |
|-------------------------|--------------------------------------|----------------------------------------------------------------------------------|
| header                  | Header                               | Header of message containing timestamp                                           |
| orientation             | geometry_msgs/Quaternion             | Orientation of IMU. Currently not set                                            |
| angular_velocity        | geometry_msgs/Vector3                | Angular velocity measurement of IMU in rad/s                                     |
| linear_acceleration     | geometry_msgs/Vector3                | Accelerometer measurement of IMU in m/(s*s)                                      |
| magnetometer            | geometry_msgs/Vector3                | Magnetometer measurement in Gauss |
| pressure                | float64                              | Pressure measurement in hPa | 
| temperature             | float64                              | Temperature measurement in degree Celsius        | 

### visensor_time_host.msg
| name                    | message type                         |  description                                                                     |
|-------------------------|--------------------------------------|----------------------------------------------------------------------------------|
| header                  | Header                               | Header of message containing timestamp of VI-Sensor                              |
| timestamp_host          | time                                 | Timestamp of the host PC when the message arrived                                |


