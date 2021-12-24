This page shows how to run the simulation code for our walking assist robot. \
Here we take the **crossing corridor scene** as an example. \
The following figure shows the robot locates at (0, -4) and faces to the y-axis.

<p align="center">
<img src="https://github.com/coolcat647/socially-aware-walker/raw/master/figures/gazebo_scene.jpg" width="75%" />
</p>

### Step 1: launch the pedsim simulator
```bash
roslaunch pedsim_simulator gym_crowd_environment.launch scene_file:=crossing_corridor.xml
# The 'scene_file' parameter is the XML file that exists in the pedsim_ros/pedsim_simulator/scenarios folder.
```

### Step 2: launch the pedsim gazebo environment
```bash
roslaunch pedsim_gazebo_plugin crossing_corridor.launch
# If you are launching in the docker container, it will take about 3 mins to load all needed gazebo materials 
```

### Step 3: spawn the robot model
```bash
# option 1:
roslaunch walker_description spawn_walker_gym.launch  # the robot will be spawn at (0, -4) and face to the y-axis.

# option 2: for other scenarios
roslaunch walker_description spawn_walker.launch      # the robot will be spawn at (0, 0) and face to the x-axis.
```
