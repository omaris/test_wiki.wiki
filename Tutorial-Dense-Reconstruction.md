The VI-Sensor stores the intrinsic and extrinsic calibration data of the cameras as well as the IMU. The calibration data can be used for stereo reconstruction. We are using the openCV library which already provides a [sample program](https://github.com/Itseez/opencv/blob/master/samples/cpp/stereo_match.cpp) for a rectification and block-matching pipeline. We provide such a sample program based on the libvisensor library and openCV in [this repo](https://github.com/skybotix/visensor_sample_applications). 

In the ```vi_sensor_stereo_block_matcher``` example in this repo, you find a ready-to-use code to perform dense reconstruction based on the image stream and the calibration from the VI-Sensor. 

To perform stereo reconstruction, the images are required to be rectified. To this end, we read the camera calibration from the VI-Sensor and compute the rectification mapping. In the file ``` vi_sensor_interface.cpp ```, we define the following function to compute this:

```c++
bool ViSensorInterface::computeRectificationMaps(void) {
  visensor::ViCameraCalibration camera_calibration_0, camera_calibration_1;
  if (!drv_.getCameraCalibration(idxCam0_, camera_calibration_0))
    return false;
  if (!drv_.getCameraCalibration(idxCam1_, camera_calibration_1))
    return false;
  int image_width = 752;
  int image_height = 480;
  double c0[9];
  double d0[5];
  double r0[9];
  double p0[12];
  double rot0[9];
  double t0[3];
  double c1[9];
  double d1[5];
  double r1[9];
  double p1[12];
  double rot1[9];
  double t1[3];
  double r[9];
  double t[3];

  d0[0] = camera_calibration_0.dist_coeff[0];
  d0[1] = camera_calibration_0.dist_coeff[1];
  d0[2] = camera_calibration_0.dist_coeff[2];
  d0[3] = camera_calibration_0.dist_coeff[3];
  d0[4] = 0.0;
  c0[0] = camera_calibration_0.focal_point[0];
  c0[1] = 0.0;
  c0[2] = camera_calibration_0.principal_point[0];
  c0[3] = 0.0;
  c0[4] = camera_calibration_0.focal_point[1];
  c0[5] = camera_calibration_0.principal_point[1];
  c0[6] = 0.0;
  c0[7] = 0.0;
  c0[8] = 1.0;
  d1[0] = camera_calibration_1.dist_coeff[0];
  d1[1] = camera_calibration_1.dist_coeff[1];
  d1[2] = camera_calibration_1.dist_coeff[2];
  d1[3] = camera_calibration_1.dist_coeff[3];
  d1[4] = 0.0;
  c1[0] = camera_calibration_1.focal_point[0];
  c1[1] = 0.0;
  c1[2] = camera_calibration_1.principal_point[0];
  c1[3] = 0.0;
  c1[4] = camera_calibration_1.focal_point[1];
  c1[5] = camera_calibration_1.principal_point[1];
  c1[6] = 0.0;
  c1[7] = 0.0;
  c1[8] = 1.0;

  for (int i = 0; i < 9; ++i) {
    rot0[i] = camera_calibration_0.R[i];
    rot1[i] = camera_calibration_1.R[i];
  }
  for (int i = 0; i < 3; ++i) {
    t0[i] = camera_calibration_0.t[i];
    t1[i] = camera_calibration_1.t[i];
  }
  Eigen::Map<Eigen::Matrix3d> RR0(rot0);
  Eigen::Map<Eigen::Vector3d> tt0(t0);
  Eigen::Map<Eigen::Matrix3d> RR1(rot1);
  Eigen::Map<Eigen::Vector3d> tt1(t1);
  Eigen::Matrix4d T0 = Eigen::Matrix4d::Zero();
  Eigen::Matrix4d T1 = Eigen::Matrix4d::Zero();
  T0.block<3, 3>(0, 0) = RR0;
  T0.block<3, 1>(0, 3) = tt0;
  T0(3, 3) = 1.0;
  T1.block<3, 3>(0, 0) = RR1;
  T1.block<3, 1>(0, 3) = tt1;
  T1(3, 3) = 1.0;
  Eigen::Matrix4d T_rel = Eigen::Matrix4d::Zero();
  T_rel = T1 * T0.inverse();
  Eigen::Map<Eigen::Matrix3d> R_rel(r);
  Eigen::Map<Eigen::Vector3d> t_rel(t);
  R_rel = T_rel.block<3, 3>(0, 0);
  t_rel << T_rel(0, 3), T_rel(1, 3), T_rel(2, 3);
  double r_temp[9];
  r_temp[0] = R_rel(0, 0);
  r_temp[1] = R_rel(0, 1);
  r_temp[2] = R_rel(0, 2);
  r_temp[3] = R_rel(1, 0);
  r_temp[4] = R_rel(1, 1);
  r_temp[5] = R_rel(1, 2);
  r_temp[6] = R_rel(2, 0);
  r_temp[7] = R_rel(2, 1);
  r_temp[8] = R_rel(2, 2);

  //cv::Mat wrapped(rows, cols, CV_32FC1, external_mem, CV_AUTOSTEP);
  cv::Mat C0(3, 3, CV_64FC1, c0, 3 * sizeof(double));
  cv::Mat D0(5, 1, CV_64FC1, d0, 1 * sizeof(double));
  cv::Mat R0(3, 3, CV_64FC1, r0, 3 * sizeof(double));
  cv::Mat P0(3, 4, CV_64FC1, p0, 4 * sizeof(double));

  cv::Mat C1(3, 3, CV_64FC1, c1, 3 * sizeof(double));
  cv::Mat D1(5, 1, CV_64FC1, d1, 1 * sizeof(double));
  cv::Mat R1(3, 3, CV_64FC1, r1, 3 * sizeof(double));
  cv::Mat P1(3, 4, CV_64FC1, p1, 4 * sizeof(double));

  cv::Mat R(3, 3, CV_64FC1, r_temp, 3 * sizeof(double));

  cv::Mat T(3, 1, CV_64FC1, t, 1 * sizeof(double));

  cv::Size img_size(image_width, image_height);

  cv::Rect roi1, roi2;
  cv::Mat Q;

  cv::stereoRectify(C0, D0, C1, D1, img_size, R, T, R0, R1, P0, P1, Q, cv::CALIB_ZERO_DISPARITY, 0,
                    img_size, &roi1, &roi2);


  cv::initUndistortRectifyMap(C0, D0, R0, P0, img_size, CV_16SC2, map00_, map01_);
  cv::initUndistortRectifyMap(C1, D1, R1, P1, img_size, CV_16SC2, map10_, map11_);

  computed_rectification_map_ = true;
  return true;
}
```

Once we compute the rectification mapping, and have a time-synchronized stereo image pair, we can rectify and densify images. This is done in the ```process_data()``` function  in the file ```vi_sensor_interface.cpp ```
```c++

void ViSensorInterface::process_data() {

  //Syncing image streams

  //If we arrive here, both queues have synced timestamps
  visensor::ViFrame::Ptr frame0 = frameQueue[idxCam0_].front();
  visensor::ViFrame::Ptr frame1 = frameQueue[idxCam1_].front();

  if (!computed_rectification_map_)
    computeRectificationMaps();

  cv::Mat img0, img1;
  img0.create(frame0->height, frame0->width, CV_8UC1);
  img0.data = frame0->getImageRawPtr();

  img1.create(frame1->height, frame1->width, CV_8UC1);
  img1.data = frame1->getImageRawPtr();

  cv::Mat img0rect, img1rect;
  cv::remap(img0, img0rect, map00_, map01_, cv::INTER_LINEAR);
  cv::remap(img1, img1rect, map10_, map11_, cv::INTER_LINEAR);

  cv::namedWindow("img_rect_cam0", CV_WINDOW_AUTOSIZE);
  cv::imshow("img_rect_cam0", img0rect);

  cv::Mat disp, disp8;
  bm_(img0rect, img1rect, disp);
  disp.convertTo(disp8, CV_8U);
  cv::namedWindow("disparity", CV_WINDOW_AUTOSIZE);
  cv::imshow("disparity", disp8);
  cv::waitKey(1);

  //We dont need the frames anymore, lets drop them
  frameQueue[idxCam0_].pop_front();
  frameQueue[idxCam1_].pop_front();
}
```