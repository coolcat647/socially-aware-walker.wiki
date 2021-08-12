This page shows the system architecture of my walking assist robot.
All of the parts correspond with **ROS packages** existing in this workspace.

<p>
<img src="https://github.com/coolcat647/socially-aware-walker/raw/master/figures/walker_system_architecture.png" width="60%" />
</p>

Module | Corresponding packages
--- | ---
Pedestrian tracking pipeline | [deep_learning/yolov4_pytorch](https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/deep_learning/yolov4_pytorch)<br/> [active_walker](https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/active_walker)<br/> [multi_object_tracking](https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/multi_object_tracking)
Socially aware personal space generator | [control/path_finding](https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/control/path_finding)
Trajectory planner | [control/path_finding](https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/control/path_finding)
Steering control | [control/path_tracking](https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/control/path_tracking)
Robot state measurement | [localization/robot_localization (EKF)](https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/localization/robot_localization)
Gazebo simulation | (pending)
