+ Depends on [ethz-asl/libpointmatcher_ros](http://wiki.ros.org/libpointmatcher_ros)
```sh
cd src
catkin_init_workspace
git clone https://github.com/ethz-asl/ethzasl_icp_mapping.git
cd ..
catkin_make
source devel/setup.sh
```

+ Build [ZJUYH/test_detection](https://github.com/ZJUYH/test_detection.git)
```sh
cd src
git clone https://github.com/ZJUYH/test_detection.git
cd ..
catkin_make
```

+ Run demo
```sh
roslaunch test_detection test_detection.launch
```