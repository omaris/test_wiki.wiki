## Getting the Camera calibration using the Service Call
In a ROS-node, you can call the calibration service call and build a tf::transform as well as extract the intrinsics using the following code snippet:

```c++
#include "visensor_msgs/visensor_calibration.h"

int main(int argc, char **argv){
    ros::init(argc, argv, "vi-sensor-calibration-node-service-call");
    ros::NodeHandle nh;
    
    ros::ServiceClient client = nh.serviceClient<visensor_msgs::visensor_calibration_service>("/get_camera_calibration");
    visensor_msgs::visensor_calibration_service srv;
    
    //Call service
    if (client.call(srv)) {
        std::cout << "Received calibration for " << srv.response.calibration.size() << " cameras." << std::endl;
        for (unsigned int i = 0; i < srv.response.calibration.size(); ++i) {
        
            //Build transform that maps a point from the imu- into the camera-frame.
            tf::Transform T_CI(
            tf::Quaternion(srv.response.calibration[i].T_CI.orientation.x,
                           srv.response.calibration[i].T_CI.orientation.y,
                           srv.response.calibration[i].T_CI.orientation.z,
                           srv.response.calibration[i].T_CI.orientation.w),
            tf::Vector3(srv.response.calibration[i].T_CI.position.x,
                        srv.response.calibration[i].T_CI.position.y,
                        srv.response.calibration[i].T_CI.position.z));
    
    
            //Send out the corresponding tf Transform.                    
            std::stringstream cam_frame_id;
            cam_frame_id << std::string("/cam") << i;
            tf::TransformBroadcaster br;        
            br.sendTransform( tf::StampedTransform( T_CI, ros::Time::now(), "/imu0", cam_frame_id.toString()));
            
            //Printing out camera intrinsics
            if (srv.response.calibration[i].dist_coeff.size() >= 4 && srv.response.calibration[i].principal_point.size() == 2 
                && srv.response.calibration[i].focal_length.size() == 2){
                
                ROS_INFO_STREAM("Intrinsics for camera" << i);
                
                ROS_INFO_STREAM("Distortion model: " << srv.response.calibration[i].dist_coeff[0] << srv.response.calibration[i].dist_coeff[1] 
                              << srv.response.calibration[i].dist_coeff[2] << srv.response.calibration[i].dist_coeff[3]);
            
                ROS_INFO_STREAM("Principal point: " << srv.response.calibration[i].principal_point[0] << " " <<  srv.response.calibration[i].principal_point[1]);
                ROS_INFO_STREAM("Focal length: " << srv.response.calibration[i].focal_length[0] << " " <<  srv.response.calibration[i].focal_length[1]);
            }
            else{
                ROS_ERROR("Calibration size not as expected. Abort, abort.");
                return 1;
            }
        }
        ROS_INFO("Received calibration from service.");
    }
    else{
         ROS_INFO("Unable to receive calibration from VI-Sensor.");
         return 1;
    }
    return 0;
}
```

## Getting the Camera calibration using a ROS callback

Equivalently, you can obtain the camera calibration using ROS callbacks:

```c++
#include "visensor_msgs/visensor_calibration.h"

//Forward decleration of callback

void calibrationCallback(const unsigned int camera_index, const visensor_msgs::visensor_calibration::ConstPtr& msg);

int main(int argc, char **argv){
  ros::init(argc, argv, "vi-sensor-calibration-node");
  ros::NodeHandle nh;
  
  const unsigned int num_cameras = 2;
  ros::Subscriber sub_calibration[num_cameras];
  
  for (unsigned int i = 0; i < num_cameras; ++i){
    std::stringstream calibration_topic;
    cam_frame_id << std::string("/cam") << i << std::string("/calibration");
    
    sub_calibration[i] = nh.subscribe<visensor_msgs::visensor_calibration>(cam_frame_id.toString(), 1, &calibrationCallback, i, _1));
  }
  ros::spin();
  return 0;
}

void CalibrationHandler::calibrationCallback(const unsigned int camera_index, const visensor_msgs::visensor_calibration::ConstPtr& msg){

    ROS_INFO_STREAM("Received calibration for camera " << camera_index);
    
    //Build transform that maps a point from the imu- into the camera-frame.
    tf::Transform T_CI(
    tf::Quaternion(msg->T_CI.orientation.x,
                   msg->T_CI.orientation.y,
                   msg->T_CI.orientation.z,
                   msg->.T_CI.orientation.w),
    tf::Vector3(msg->T_CI.position.x,
                msg->T_CI.position.y,
                msg->T_CI.position.z));


    //Send out the corresponding tf Transform.                    
    std::stringstream cam_frame_id;
    cam_frame_id << std::string("/cam") << camera_index;
    tf::TransformBroadcaster br;        
    br.sendTransform( tf::StampedTransform( T_CI, ros::Time::now(), "/imu0", cam_frame_id.toString()));
    
    //Printing out camera intrinsics
    if (msg->dist_coeff.size() >= 4 && msg->principal_point.size() == 2 
        && msg->focal_length.size() == 2){
        
        ROS_INFO_STREAM("Intrinsics for camera" << i);
        
        ROS_INFO_STREAM("Distortion model: " << msg->dist_coeff[0] << msg->dist_coeff[1] 
                      << msg->dist_coeff[2] << msg->dist_coeff[3]);
    
        ROS_INFO_STREAM("Principal point: " << msg->principal_point[0] << " " <<  msg->principal_point[1]);
        ROS_INFO_STREAM("Focal length: " << msg->focal_length[0] << " " <<  msg->focal_length[1]);
    }
    else{
        ROS_ERROR("Calibration size not as expected. Abort, abort.");
    }
}

```