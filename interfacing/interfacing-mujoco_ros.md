[**HOME**](Home) > [**Interfacing the Simulation**](interfacing-mujoco_ros)

<a name="info">

## General Information
</a>

The assembly simulation environments are built using [mujoco_ros](https://github.com/ubi-agni/mujoco_ros_pkgs), our framework wrapping the physics engine [MuJoCo](https://mujoco.org/) with [ROS 1](https://www.ros.org/).
As interfaces to the simulation, we use ROS: 
We provide sensor data streams via rostopics, static information via the ROS parameter server, and ROS service/action calls to pause/unpause, step through or shut down the simulation. To control the simulated robot, ROS control is available.

<a name="reqs">

### Requirements
</a>
We recommend using ROS Noetic. ROS Melodic might work, but is untested and is likely to cause compatibility issues.

<a name="eval-test">

## Eval/Test Mode
</a>

The simulation server can be started in eval or test mode. Eval mode is meant to simulate a scored competition run, whereas testing mode is a more development-friendly mode meant for the development and training of machine learning models. 
Train mode offers more information, e.g., in the form of additional ground truth topics for sensor data (denoted by a `_GT` suffix), and allows otherwise forbidden services, e.g., to get/set positions or properties of simulated bodies.

<a name="no-docker">

## Testing without Dockerizing Your Code
</a>

Instead of going through the process of always building your docker image, i.e., building your catkin workspace from scratch, each time you change a line of code, you alternatively can launch the simulation server by running `docker run --rm --net=host -it s4dx/assembly_server task:=TASK`, replacing TASK with either `screwing` or `plugging`.
Additionally, you can provide the following options after the task (values have to be defined with `:=`):

Var         | verbose   | eval_mode | headless  | difficulty_level                   |
------------|-----------|-----------|-----------|------------------------------------|
values      | true/false| true/false| true/false| 1-3 for screwing, 0-3 for plugging |
description | whether to print verbose sim output | whether to start in eval mode | whether to run headless | difficulty level of the task|

> **Warning**
> The `--net=host` option runs the docker image without any network restrictions. So be extra careful and double-check that the image is downloaded from the official source and does not contain any harmful code.

When started with the `--net=host` option, you can directly connect to the ROS master from your host machine, i.e., you can visualize the scene via `rviz` or display the camera image via `rqt_image`, and you can directly launch your application via roslaunch.

> :information_source: **Note**:
> This requires your workspace to extend the assembly_server install space found in the server docker image, which can be copied to your host machine. The docker server is based on an Ubuntu 20.04 image; on request, we can also provide an 18.04 build version.

#### Issues with X
In case you face X related errors when using `--net=host` (i.e., the server launch fails and prints `Display invalid, too many tries`), check which display names are already taken on your host machine by executing the `w` command and inspecting the FROM column (e.g. :0, :1, ...).
By default, the server will create display :4, but you can provide the container with an arbitrary display name which is not already taken, e.g. 3, by adding `-e CREATE_DISPLAY=3` to the docker run command.  

> :information_source: **Note**:
> A more accurate list of open displays can be gathered by inspecting the content of /tmp/.X11-unix.

## Task Cycle

After starting the simulation docker, the simulation will be paused until you intiailize a ROS node and call the `/user_ready` ROS service. This must be your first interaction with the simulation.

The simulation will be unpaused and you can access all information provided by the simulation and control the robot via ROS. 
For the screw assembly the `/get_assembly_status` service call will provide information about the current status of the simulation and how long it took to complete the sub tasks of the screwing task. 
For the screwing use case the simulation will be paused if the task is solved or fails (e.g. if an object drops to the floor and cannot be recovered).

The `/reload_with_old_scene` and `/reload_with_new_scene` service calls can be used to restart the assembly. If this service is called before the assembly is finished the running assembly will be aborted. Note that the `/reload_with_old_scene` service is not available in eval mode. 
After reloading the `/user_ready` service has to be called again before any other interaction with the simulation. 
> :warning: **Warning**:
> Any used controllers have to be reloaded and restarted on each reload.

> :warning: **warning**:
> Also keep in mind that on reloading the scene the ROS time resets to 0. Depending on your code, you might have to handle time resets explicitly! 


Please find an example of how to interact with the simulation for the screwing use case [here](https://github.com/DavidPL1/assembly_example/blob/reload-service/docker/assembly_example_ros/nodes/assembly_screw).
