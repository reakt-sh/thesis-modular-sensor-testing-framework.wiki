## Literature Review for modular approach 

Problem: How to apply Sensors based on literature?

* https://www.researchgate.net/publication/394090755_Multi-sensors_Setup_and_Placement_with_Simulation_Using_ROS_and_GAZEBO
* https://www.nature.com/articles/s41598-025-94723-6
* https://www.researchgate.net/publication/347981102_Event-triggered_coordination_of_omnidirectional_robots_over_Gazebo


## Modular Sensor System – Implementation Plan
1. Define Areas of Interest (AOIs) as coordinate frames in the train model
2. Define multiple mount points inside each AOI
3. Keep sensors as separate SDF models
4. Create a Sensor YAML API controlling:
* * sensor type
* * AOI selection
* * mount index
* * FoV, range
* * offsets (xyz + rpy)
5. Python loader will:
* * load the train SDF
* * load sensors.yaml
* * snap sensor to AOI plane
* * apply face-normal orientation
* * insert sensor SDF into the train
* * Apply simple quality checks using FoV and bounding-box intersection
* * Spawn final SDF with all sensors attached