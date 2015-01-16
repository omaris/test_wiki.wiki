## Cameras


| parameter                | description                                                                      |
|--------------------------|----------------------------------------------------------------------------------|
| Cameras                  |                                                                                  |
| aec_enable               | enables the camera internal auto exposure controler.                             |
| coarse_shutter_width     | If aec_enable is set to false, the fixed exposure time is set by this parameter. |
| min_coarse_shutter_width | Sets the lower limit for the automatic exposure control range.                   |
| max_coarse_shutter_width | Sets the upper limit for the automatic exposure control range.                   |
| aec_low_pass_filter      | The number of frames the camera should use to calculate the auto exposure.       |
| agc_enable               | enables the camera internal automatic analog gain controler.                     |
| global_analog_gain       | if agc_enable is set to false this parameters set the analog gain.               |
| max_analog_gain          | Sets the upper limit for the automatic analog gain control range.                |
| row_flip                 | enables vertical mirroring on the camera chip (breaks the factory calibration)   |
| column_flip              | enables horizontal mirroring on the camera chip (breaks the factory calibration) |

| parameter                | type | default | min | max   |
|--------------------------|------|---------|-----|-------|
| Cameras                  |      |         |     |       |
| aec_enable               | bool | 1       | 0   | 1     |
| coarse_shutter_width     | uint | 480     | 2   | 32765 |
| min_coarse_shutter_width | uint | 2       | 2   | 32765 |
| max_coarse_shutter_width | uint | 100     | 2   | 32765 |
| aec_low_pass_filter      | uint | 0       | 0   | 16    |
| agc_enable               | bool | 1       | 0   | 1     |
| global_analog_gain       | uint | 16      | 16  | 64    |
| max_analog_gain          | uint | 64      | 16  | 64    |
| row_flip                 | bool | 0       | 0   | 1     |
| column_flip              | bool | 0       | 0   | 1     |