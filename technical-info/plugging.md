[**HOME**](Home) > [**TECHNICAL INFO: PLUGGING**](plugging)

# Short Description

# Object Information

The sections below list the objects and their attached sensors and attributes.

**Properties**

Properties can be found in the rosparam server under the depicted name. To get the full path, run `rosparam list | grep PROPERTY_NAME` while the simulation runs.

**Sensors**

Sensor topics can be listened to from the command line by running `rostopic echo /PATH/TO/SENSOR`, e.g., `rostopic echo /screw_top_pos`. 
Each sensor publishes a second topic without noise if testing mode is active. These topics can be reached by simply appending the `_GT` suffix to the topic path.

> **Note**: The higher you choose the difficulty level, the less information you are provided with and the noisier the sensors get.

**Difficulty levels**

There are 4 levels of difficulty for the plugging task:

Difficulty 0 (baseline)

    Cylindrical plug geometry
    Slight overall sensor noise
    No offset perturbation to the frame's pose 
    Hight friction gripper fingers

Difficulty 1 (localization)

    Varying plug geometry
    Realistic overall sensor noise
    Offset perturbation to the frame's pose
    Hight friction gripper fingers

Difficulty 2 (slippage)

    Varying plug geometry
    Realistic overall sensor noise
    No offset perturbation to the frame's pose
    Medium friction gripper fingers

Difficulty 3 (combined)

    Varying plug geometry
    Realistic overall sensor noise
    Offset perturbation to the frame's pose
    Medium friction gripper fingers

# Scoring

For the scoring, the sub-tasks are weighted as shown in the following table:

| sub-task                      | weight $w_s$ |
|-------------------------------|--------------|
| Pick up the plug              | 10           |
| Localize the frame            | 35           |
| Align the plug into the frame | 35           |
| Click-insert the plug         | 20           |

Each sub-task must be completed within 30 seconds; otherwise, the whole run will be terminated prematurely during evaluation.

The task will be evaluated for a fixed number of iterations on each difficulty level. Initial poses of objects will be randomized across iterations but identical for all participants. The total score is aggregated as the weighted sum of all successfully completed sub-tasks over all iterations, as shown in the following equation,

$$  \text{score} = \sum_{d \in D} \sum_{s \in S} w_{s} \cdot P(d,s)\, $$

where $D$ is the set of difficulty levels, $S$ is the set of sub tasks, $w_s$ is the weight of sub task $s$ as indicated above, and $P(d,s)$ is the success rate of sub task $s$ on difficulty level $d$.

In the case of ties, we break them by dividing the scores by the sum of the weighted time the solutions took to achieve them, i.e.,

$$ \text{tiebreak score} = \frac{\text{score}}{\sum_{d \in D} \sum_{s \in S} w_s \cdot T(d,s)}, $$

where $T(d,s)$ denotes the mean required time to solve sub task $s$ on difficulty level $d$. All other expressions are identical to the ones in the equation for score calculation.