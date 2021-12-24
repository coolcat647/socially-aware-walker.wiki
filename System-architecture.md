This page shows the system architecture of my walking assist robot.
All of the modules correspond with the **ROS packages** and the **launch files**.

<p align="center">
<img src="https://github.com/coolcat647/socially-aware-walker/raw/master/figures/walker_system_architecture.png" width="75%" />
</p>

|Module            | Corresponding packages | Main launch file   |
| :--------------- | :-------------         | :----------------- |
|Pedestrian tracking pipeline | [- deep_learning/yolov4_pytorch][yolov4_pytorch]<br/> [- active_walker][active_walker]<br/> [- multi_object_tracking][multi_object_tracking] | ``` roslaunch multi_object_tracking mot2d_sim.launch ``` or<br/> ``` roslaunch multi_object_tracking mot2d_real.launch``` |
|Socially aware personal<br/>space generator | [- control/path_finding][path_finding] | (merged to the following instruction.) |
|Trajectory planner | [- control/path_finding][path_finding] | ``` astar_path_finding_only_scan.launch``` or<br/> ```astar_path_finding_with_original_proxemics.launch``` or<br/> ```astar_path_finding_with_social_proxemics.launch ``` or<br/> ``` astar_path_finding_comfort_based.launch``` |
|Steering control | [- control/path_tracking][path_tracking] | ``` path_tracking_autonomous.launch ``` or<br > ```path_tracking_with_user_pushing.launch``` |
|Robot state measurement | [- localization/robot_localization (EKF)][robot_localization] | (:exclamation:Only for the real robot:exclamation:)<br/> ```roslaunch robot_localization ekf_walker.launch``` |
|Gazebo simulation | [- simulation/walker_description][walker_description]<br/> [- simulation/pedsim_ros][pedsim_ros] | (pending) |


[yolov4_pytorch]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/deep_learning/yolov4_pytorch
[active_walker]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/active_walker
[multi_object_tracking]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/multi_object_tracking
[path_finding]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/control/path_finding
[path_tracking]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/control/path_tracking
[robot_localization]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/localization/robot_localization
[walker_description]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/simulation/walker_description
[pedsim_ros]: https://github.com/coolcat647/socially-aware-walker/tree/master/catkin_ws/src/simulation/pedsim_ros
