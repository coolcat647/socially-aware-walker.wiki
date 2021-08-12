To run the project code, please ensure that you have met the prerequisites below. \
We **highly recommend you use our pre-built docker image**  to reproduce this project. \
If you want to add any additional packages in the docker images, we also provide the option to build the docker image from local.

## Contents
* [System level dependencies](https://github.com/coolcat647/active-walker/wiki/Prerequisite#System-level-dependencies)
* [Option I. Install the dependencies directly](https://github.com/coolcat647/active-walker/wiki/Prerequisite#option-i-install-the-dependencies-directly)
* [Option II. Use pre-built docker image](https://github.com/coolcat647/active-walker/wiki/Prerequisite#option-ii-use-pre-built-docker-image)
* [Option III. Build the docker image from local](https://github.com/coolcat647/active-walker/wiki/Prerequisite#option-iii-build-the-docker-image-from-local)
---

## System level dependencies
For user who do not use docker
> - Ubuntu 18.04
> - Nvidia driver >= 410.48
> - ROS melodic (full-desktop version)
> - Gazebo 9
> - Python2.7 & Python3
> - pip2 & pip3 tools
> - Pytorch >= 1.2.0 & torchvision >= 0.4.0

For user who use docker
> - Ubuntu 16.04 / 18.04
> - Nvidia driver >= 410.48
> - Docker >= 19.03.13
> - Nvidia-docker >= 2.5.0



## Option I. Install the dependencies directly

a. Other dependencies (Please check out "Trouble shooting section" once you get installation problem.)
```bash
$ sudo apt-get install -y libavcodec-dev \
  gfortran \
  llvm-8 \
  libswscale-dev \
  libgeographic-dev \
  ros-melodic-geographic-msgs \
  ros-melodic-driver-base \
  ros-melodic-vision-opencv \
  ros-melodic-pcl-ros \
  ros-melodic-camera-info-manager \
  python-pip \
  python3-pip

$ pip2 install --user empy

$ pip3 install --user rospkg \
  empy \
  llvmlite==0.32.1 \
  numba==0.43.1 \
  scipy==1.4.1 \
  filterpy==1.4.5 \
  gdown
```
c. Compile the ROS workspace
```bash
# In the catkin_ws/
source compile_py36.sh
```


## Option II. Use pre-built docker image
```bash
# Option a. docker image for PC (amd64)
docker pull coolcat647/walker-docker:cuda10.0

# Option b. docker image for Nvidia embedded board (arm64)
[TODO]

-------- Downloading docker image from dockerhub (takes ~10 mins) --------
# In the project root
source docker_run.sh [cuda10 | same]  # arg: cuda10 --> launch a new container
                                      # arg: same   --> enter the same container
---------------- Launching the docker container -----------------
# In the catkin_ws/
source compile_py36.sh   # (takes ~10 mins)
```

## Option III. Build the docker image from local
```bash
# In the Dockerfiles/
source docker_build.sh

-------- Building docker image from dockerhub (takes ~20 mins) --------
# In the project root
source docker_run.sh [cuda10 | same]  # arg: cuda10 --> launch a new container
                                      # arg: same   --> enter the same container
---------------- Launching the docker container -----------------
# In the catkin_ws/
source compile_py36.sh   # (takes ~10 mins)

```