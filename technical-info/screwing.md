[**HOME**](Home) > [**TECHNICAL INFO: SCREWING**](screwing)

# Short Description

For this task, a screw, a nut, and a fixture are placed on the workspace table. The goal is to thread the screw into the nut. This requires solving the following sub tasks: pick up the nut, place the nut into the fixture, pick up the screw, align screw into nut, and tighten the screw. Each sub task should be completed within 5 minutes, otherwise the whole run will be terminated prematurely.

# Object Information

The sections below list the objects, as well as their attached sensors and attributes.

**Properties**

Properties can be found in the rosparam server under the depicted name. The get the full path, run `rosparam list | grep PROPERTY_NAME` while the simulation is running.

**Sensors**

Sensor topics can be listened to from the command line by running `rostopic echo /PATH/TO/SENSOR`, e.g. `rostopic echo /screw_top_pos`. 
If testing mode is active, each sensors publishes a second topic without noise. These topics can be reached by simply appending the `_GT` suffix to the topic path.

> **Note**: The higher you choose the difficulty level, the less information you are provided with and the more noisy the sensors get.

## Screw 
The following image displays the information available for the screw object in the scene.
The red circles indicate the locations of the position sensors. Note, for each position sensor, there exists a quaternion sensor at the exact same location.

[[/imgs/screwing/screw.png|screw image]]

## Nut

The following image displays the information available for the nut object in the scene.
The red circles indicate the locations of the position sensors. Note, for each position sensor, there exists a quaternion sensor at the exact same location.



[[/imgs/screwing/nut.png|nut image]]


## Fixture

The following image displays the information available for the fixture object in the scene.
The red circles indicate the locations of the position sensors. Red arrows denote width, length, or height properties. Note, for each position sensor, there exists a quaternion sensor at the exact same location.


[[/imgs/screwing/fixture.png|fixture image]]


# Scoring

TODO