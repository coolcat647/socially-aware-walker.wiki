This page shows the system architecture of my walking assist robot.
All of the parts correspond with **ROS packages** existing in this workspace.

<p>
<img src="https://github.com/coolcat647/socially-aware-walker/raw/master/figures/walker_system_architecture.png" width="60%" />
</p>

|Module          | Corresponding packages | Main launch file   |
| :------------- | :-------------         | :----------------- |
|Pedestrian tracking pipeline | [deep_learning/yolov4_pytorch][yolov4_pytorch]<br/> [active_walker][active_walker]<br/> [multi_object_tracking][multi_object_tracking] | ``` roslaunch multi_object_tracking mot2d_sim.launch ``` or <br/> ``` roslaunch multi_object_tracking mot2d_real.launch``` |
|Socially aware <br/>personal space generator | [control/path_finding][path_finding] | (merged to below instruction) |
|Trajectory planner | [control/path_finding][path_finding] | ``` roslaunch path_finding astar_path_finding_only_scan.launch``` or <br/> ``` roslaunch path_finding astar_path_finding_with_social_proxemics.launch ``` or <br/> ``` roslaunch path_finding astar_path_finding_comfort_based.launch```
|Steering control | [control/path_tracking][path_tracking] |
|Robot state measurement | [localization/robot_localization (EKF)][robot_localization] |
|Gazebo simulation | (pending) |


[yolov4_pytorch]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/deep_learning/yolov4_pytorch
[active_walker]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/active_walker
[multi_object_tracking]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/multi_object_tracking
[path_finding]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/control/path_finding
[path_tracking]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/control/path_tracking
[robot_localization]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/localization/robot_localization
