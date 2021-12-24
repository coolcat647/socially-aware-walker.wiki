This page shows how to run the simulation code for our walking assist robot. \
Here we take the **crossing corridor scene** as an example. \
The following figure shows the robot locates at (0, -4) and faces to the y-axis.

<p align="center">
<img src="https://github.com/coolcat647/socially-aware-walker/raw/master/figures/gazebo_scene.jpg" width="75%" />
</p>

### Step 1: launch the pedsim simulator (terminal #1)
```bash
roslaunch pedsim_simulator gym_crowd_environment.launch scene_file:=crossing_corridor.xml
# The 'scene_file' parameter is the XML file that exists in the pedsim_ros/pedsim_simulator/scenarios folder.
# It also opens the RVIZ automatically.
```

### Step 2: launch the pedsim gazebo environment (terminal #2)
```bash
roslaunch pedsim_gazebo_plugin crossing_corridor.launch
# If you are launching in the docker container, it will take about 3 mins to load all needed gazebo materials 
```

### Step 3: spawn the robot model (terminal #3)
```bash
# option 1:
roslaunch walker_description spawn_walker_gym.launch  # the robot will be spawn at (0, -4) and face to the y-axis.

# option 2: for other scenarios
roslaunch walker_description spawn_walker.launch      # the robot will be spawn at (0, 0) and face to the x-axis.
```

Then check if the robot sensors work well or not by RVIZ
| front camera | 2D LiDAR |
| -- | -- |
| <img src="https://github.com/coolcat647/socially-aware-walker/raw/master/figures/gazebo_camera.png" width="75%" /> | <img src="https://github.com/coolcat647/socially-aware-walker/raw/master/figures/gazebo_lidar.png" width="50%" /> |

### Step 4: unpause the pedestrians (terminal #4)
```bash
rosservice call /pedsim_simulator/unpause_simulation "{}"

```

### Step 4: Start the pedestrian tracking, path finding, and path following node (use terminal #4 - #6)
```bash
# Terminal 4
roslaunch multi_object_tracking mot2d_sim.launch

# Terminal 5
roslaunch path_finding astar_path_finding_with_social_proxemics.launch

# Option I: Terminal 6 for autonomous mode
roslaunch path_tracking path_tracking_autonomous.launch

# Option II: Terminal 6 for user guiding mode
roslaunch path_tracking path_tracking_with_user_pushing_sim.launch
# if you run the robot with user guiding mode, you also need to trigger the user pushing action by:
rosservice call /walker/trig_pushing_action "duration_in_seconds: 120.0" 
```

In the user guiding mode, the simulated user push force will produce as the following waveform to simulate the pushing action of the elder.
<p align="center">
<img src="https://github.com/coolcat647/socially-aware-walker/raw/master/figures/simulated_push_motion.png" width="50%" />
</p>

### Step 5: Assign the robot destination in RVIZ and start navigation


