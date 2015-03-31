The configuration of the VI-Sensor ROS interface is done via the dynamic reconfigure interface. You can launch the gui via `rosrun rqt_reconfigure rqt_reconfigure`.

### Parameter Descriptions
| parameter                | description                                                                      |
|--------------------------|----------------------------------------------------------------------------------|
| `agc_enable`               | enables the camera internal automatic analog gain controller.                     |
| `cam_max_analog_gain`          | Sets the upper limit for the automatic analog gain control range. Divide by 16 to get physical gain.                |
| `global_analog_gain`       | if agc_enable is set to false this parameters set the analog gain. Divide by 16 to get physical gain.               |
| `cam_global_analog_gain_attenuation`       | Set physical gain to 0.75.               |
| `cam_aec_enable`               | enables the camera internal auto exposure controller.                             |
| `cam_min_coarse_shutter_width` | Sets the lower limit for the automatic exposure control range. Multiply by `(752+94) * 1.0 / 25.0e6` to obtain ms                    |
| `cam_max_coarse_shutter_width` | Sets the upper limit for the automatic exposure control range. Multiply by `(752+94) * 1.0 / 25.0e6` to obtain ms                    |
| `cam_min_coarse_shutter_width`     | If aec_enable is set to false, the fixed exposure time is set by this parameter. Multiply by `(752+94) * 1.0 / 25.0e6` to obtain ms |
| `aec_low_pass_filter`      | The number of frames the camera should use to calculate the auto exposure.       |
| `agc_enable`               | enables the camera internal automatic analog gain controller.                     |
| `global_analog_gain`       | if agc_enable is set to false this parameters set the analog gain.               |
| `max_analog_gain`          | Sets the upper limit for the automatic analog gain control range.                |
| `row_flip`                 | enables vertical mirroring on the camera chip (breaks the factory calibration)   |
| `column_flip`              | enables horizontal mirroring on the camera chip (breaks the factory calibration) |