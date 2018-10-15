Essentially follow the README instructions. Read through these tips as you go:

1. When running ./build_ros.sh, use [this fix](https://github.com/raulmur/ORB_SLAM2/issues/494#issuecomment-354346674) and apply it to the ORB_SLAM2/Examples/ROS/ORB_SLAM2/CMakeLists.txt file

To launch ORBSLAM, use the following command (Be sure to be in the ORB_SLAM2 directory):

`./Examples/ROS/ORB_SLAM2/RGBD Vocabulary/ORBvoc.txt Examples/ROS/ORB_SLAM2/Asus.yaml` 

Launch the camera with:

`roslaunch openni2_launch openni2.launch`
