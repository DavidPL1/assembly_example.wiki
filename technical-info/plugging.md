[**HOME**](Home) > [**TECHNICAL INFO: PLUGGING**](plugging)

# Short Description

# Object Information

The sections below list the objects, as well as their attached sensors and attributes.

**Properties**

Properties can be found in the rosparam server under the depicted name. The get the full path, run `rosparam list | grep PROPERTY_NAME` while the simulation is running.

**Sensors**

Sensor topics can be listened to from the command line by running `rostopic echo /PATH/TO/SENSOR`, e.g. `rostopic echo /screw_top_pos`. 
If testing mode is active, each sensors publishes a second topic without noise. These topics can be reached by simply appending the `_GT` suffix to the topic path.

> **Note**: The higher you choose the difficulty level, the less information you are provided with and the more noisy the sensors get.

# Scoring