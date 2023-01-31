[**HOME**](Home) > [**Interfacing the Simulation**](interfacing-mujoco_ros)

Table of contents

<a name="info">

## General Information
</a>

The assembly simulation environments are built using [mujoco_ros](https://github.com/ubi-agni/mujoco_ros_pkgs), our framework wrapping the physics engine [MuJoCo](https://mujoco.org/) with [ROS 1](https://www.ros.org/).
As interfaces to the simulation we use ROS: 
We provide sensor data streams via rostopics, static information via the ROS parameter server, ROS service/action calls to pause/unpause, step through or shutdown the simulation, and to control the simulated robot, ROS control is available.

<a name="reqs">

### Requirements
</a>
We recommend using ROS Noetic. ROS Melodic might work, but is untested but is likely to cause compatibility issues.

<a name="eval-test">

## Eval/Test Mode
</a>

The simulation server can be started in eval or test mode. Eval mode is meant to simulate a scored competition run, whereas testing mode is a more development friendly mode meant for development and training of machine learning models. 
Train mode offers more information, e.g. in the form of additional ground truth topics for sensor data (denoted by a `_GT` suffix), and allows otherwise forbidden services, e.g. to get/set positions or properties of simulated bodies.

<a name="no-docker">

## Testing without Dockerizing Your Code
</a>

Instead of going through the process of always building your docker image, i.e. building your catkin workspace from scratch, each time you change a line of code, you alternatively can launch the simulation server by running `docker run --rm --net=host -it s4dx/assembly_server task:=TASK`, replacing TASK with either `screwing` or `plugging`.
Additionally you can provide the following options after task (values have to be defined with `:=`):

Var         | verbose   | eval_mode | headless  | difficulty_level                   |
------------|-----------|-----------|-----------|------------------------------------|
values      | true/false| true/false| true/false| 1-3 for screwing, 1-4 for plugging |
description | whether to print verbose sim output | whether to start in eval mode | whether to run headless | difficulty level of the task|

> **Warning**
> The `--net=host` option runs the docker image without any network restrictions. So be extra careful and doublecheck that the image is downloaded from the official source and does not contain any harmful code.

When started with the `--net=host` option, you can directly conntect to the ROS master from your host machine, i.e. you can visualize the scene via `rviz` or display the camera image via `rqt_image`, and you can directly launch your application via roslaunch.

> **Note**
> This requires your workspace to extend the assembly_server installspace found in the server docker image, which can be copied to your host machine. The docker server is based on an Ubuntu 20.04, on request we can also provide a 18.04 build version.