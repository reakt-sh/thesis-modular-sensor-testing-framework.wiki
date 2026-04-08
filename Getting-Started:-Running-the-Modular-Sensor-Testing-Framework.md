Getting Started: Running the Modular Sensor Testing Framework

This page explains how to run the modular sensor testing framework of the thesis project as a first-time user. It is written as a practical technical guide for setting up and executing experiments inside the existing containerized runtime.

The workflow described here follows the staged execution logic of the framework: first the world is started, then the base train is spawned, then Areas of Interest are generated, then train-relative sensor slots are derived, and finally the sensor-equipped train is generated and spawned. This staged structure reflects the framework design described in the thesis  ￼.

Prerequisites

This guide assumes the following are already available:
	•	Docker is running
	•	the development container is already started
	•	VNC or noVNC is already working
	•	the ROS2 workspace is mounted inside the container
	•	you are working inside the container shell

Repository Structure

The relevant project package is:

Datatrain_ws/ros2_ws/src/rail_demo/rail_demo

The most important directories are:

config/    # YAML configuration files
launch/    # ROS2 launch files
models/    # base models and generated train models
worlds/    # Gazebo world files

Important Model and Artifact Locations

Base train models must be placed in:

rail_demo/models/base_models/<train_model>/model.sdf

World files must be placed in:

rail_demo/worlds/<world_name>.sdf

Generated train models are written to:

rail_demo/models/generated_train/

Generated slot files are written to:

rail_demo/config/generated_sensor_positions_world.yaml
rail_demo/config/generated_sensor_positions_relative.yaml

Required Configuration Files

Before running the framework, make sure the following files exist in:

rail_demo/config/

Required files:
	•	simulation_config.yaml
	•	aois.yaml
	•	sensors.yaml
	•	sensor_assignment.yaml
	•	bridge.yaml

Purpose of Each File

simulation_config.yaml
Defines the basic experiment context:
	•	selected world
	•	selected base train model
	•	train spawn pose
	•	pose of the sensor_mount_link relative to base_link

aois.yaml
Defines Areas of Interest around the train.

Each AoI contains:
	•	pose
	•	geometric size
	•	grid resolution

These AoIs define admissible mounting regions from which candidate sensor slots are generated.

sensors.yaml
Defines the available sensor types and their parameters.

sensor_assignment.yaml
Maps generated slot names to sensor names.

bridge.yaml
Defines which Gazebo topics are bridged into ROS2.

Framework Assumptions

The current implementation assumes the following:
	•	the selected train exists as a valid SDF model
	•	the train model contains a base_link
	•	the train SDF contains the following XML comment markers:

<!-- AUTO-GENERATED SENSOR LINKS -->
<!-- END AUTO-GENERATED SENSOR LINKS -->

These markers are required because the framework injects generated debug links and sensor links into the train model at this location.

Preparing the Environment

Inside the container, the workspace must be built and sourced before launching the framework.

A helper script is already available:

docker/dev-scripts/run_demo.sh

This script:
	•	sources the ROS2 Jazzy underlay from /opt/ros/jazzy/setup.bash
	•	builds the workspace using colcon build --symlink-install
	•	sources the workspace overlay
	•	exports DISPLAY=:1 so Gazebo can render inside the VNC session

Run:

cd /ws
bash docker/dev-scripts/run_demo.sh

If your workspace is mounted somewhere else, adjust WS_DIR accordingly.

Execution Overview

The recommended workflow is:
	1.	start the simulation world
	2.	spawn the base train
	3.	spawn AoIs and generate world-space candidate slots
	4.	run the debug AoI step to transform those slots into train-relative poses
	5.	spawn the final sensor-equipped train

This matches the configuration and generation workflow described in the thesis: experiment context, AoI instantiation, slot generation, coordinate transformation, sensor assignment, and final generated train execution  ￼.

⸻

Step 1: Start the World

Launch the Gazebo world and the required middleware bridges:

ros2 launch rail_demo world_spawn.launch.py

This launch file:
	•	reads the configured world from simulation_config.yaml
	•	starts the Gazebo server
	•	starts the Gazebo GUI
	•	sets the required model paths
	•	starts the ROS-Gazebo service bridges
	•	starts the configured Gazebo-to-ROS2 topic bridge

The selected world is taken from:

simulation:
  world: <world_name>

If the .sdf suffix is omitted, it is added automatically by the launch file.

⸻

Step 2: Spawn the Base Train

Open a second terminal inside the same container and run:

source /opt/ros/jazzy/setup.bash
source /ws/install/setup.bash
ros2 launch rail_demo train_spawn.launch.py

This step:
	•	reads simulation_config.yaml
	•	resolves the selected base train model
	•	deletes any existing train entity with the same name
	•	spawns the train into the configured world at the configured pose

At this stage, the train acts as the geometric reference for the next placement-related steps.

⸻

Step 3: Spawn AoIs and Generate World-Space Candidate Slots

Now run:

ros2 launch rail_demo aoi_spawn.launch.py

This step:
	•	reads aois.yaml
	•	spawns visual AoI planes in the simulation world
	•	generates grid-based candidate positions for each AoI
	•	writes the generated candidate slots to:

config/generated_sensor_positions_world.yaml

This file contains the generated sensor slots in world coordinates.

This stage is useful for checking:
	•	whether the AoIs are positioned correctly
	•	whether the selected grid resolution is correct
	•	whether the candidate slots appear in the intended regions

⸻

Step 4: Generate the Debug Train and Transform Slots into Train-Relative Poses

Next, run:

ros2 launch rail_demo aoi_spawn_debug.launch.py

This step performs the central transformation stage of the framework.

It:
	•	loads the train spawn pose and the configured sensor_mount_link pose
	•	creates a generated debug version of the train
	•	injects:
	•	sensor_mount_link
	•	AoI planes
	•	slot markers
	•	transforms world-space slot poses into poses relative to sensor_mount_link
	•	writes the final train-relative placement file to:

config/generated_sensor_positions_relative.yaml

This file is the final placement source used for actual sensor integration.

You should rerun this step whenever you change:
	•	the train model
	•	the train spawn pose
	•	the sensor mount pose
	•	the AoI definitions
	•	the AoI grid discretization

⸻

Step 5: Spawn the Final Train with Sensors

Finally, run:

ros2 launch rail_demo sensor_spawn.launch.py

This step:
	•	reads:
	•	sensors.yaml
	•	sensor_assignment.yaml
	•	generated_sensor_positions_relative.yaml
	•	resolves the slot-to-sensor assignments
	•	generates the sensor SDF blocks
	•	injects them into the base train SDF
	•	writes the final generated train model to:

models/generated_train/model_with_sensors.sdf

	•	spawns the final sensor-equipped train into the simulation

At this point, the full experiment instance is running.

⸻

Full Quick Start

Assuming your workspace is mounted at /ws, the complete sequence is as follows.

First prepare the workspace:

cd /ws
bash docker/dev-scripts/run_demo.sh

Then use separate terminals for the staged launch sequence.

Terminal 1

source /opt/ros/jazzy/setup.bash
source /ws/install/setup.bash
ros2 launch rail_demo world_spawn.launch.py

Terminal 2

source /opt/ros/jazzy/setup.bash
source /ws/install/setup.bash
ros2 launch rail_demo train_spawn.launch.py

Terminal 3

source /opt/ros/jazzy/setup.bash
source /ws/install/setup.bash
ros2 launch rail_demo aoi_spawn.launch.py

Terminal 4

source /opt/ros/jazzy/setup.bash
source /ws/install/setup.bash
ros2 launch rail_demo aoi_spawn_debug.launch.py

Terminal 5

source /opt/ros/jazzy/setup.bash
source /ws/install/setup.bash
ros2 launch rail_demo sensor_spawn.launch.py


⸻

Adding New Assets

Adding a New Train Model

Place the model here:

rail_demo/models/base_models/<your_train_model>/model.sdf

Then reference it in simulation_config.yaml:

simulation:
  train_model: <your_train_model>

The model should:
	•	be a valid SDF model
	•	contain a base_link
	•	contain the generated-link injection marker block

Adding a New World

Place the world here:

rail_demo/worlds/<your_world>.sdf

Then reference it in simulation_config.yaml:

simulation:
  world: <your_world>

or:

simulation:
  world: <your_world>.sdf

Both forms are supported.

Adding New Sensors

Define new sensors in:

rail_demo/config/sensors.yaml

Then assign them in:

rail_demo/config/sensor_assignment.yaml

The current prototype supports these sensor categories:
	•	gpu_lidar
	•	camera
	•	depth_camera
	•	rgbd_camera
	•	imu
	•	navsat
	•	magnetometer

Adding or Changing Placement Regions

Edit:

rail_demo/config/aois.yaml

Each AoI defines:
	•	a name or entity name
	•	pose
	•	width and depth
	•	grid rows and columns
	•	optional visual parameters

After modifying AoIs, rerun:
	1.	aoi_spawn.launch.py
	2.	aoi_spawn_debug.launch.py
	3.	sensor_spawn.launch.py

⸻

Important Generated Artifacts

World-Space Slot File

config/generated_sensor_positions_world.yaml

Contains the candidate slot positions generated from the AoIs in world coordinates.

Train-Relative Slot File

config/generated_sensor_positions_relative.yaml

Contains the transformed slot poses relative to sensor_mount_link. This is the final placement source for sensor generation.

Generated Debug Train

models/generated_train/model_with_debug_aois.sdf

Useful for visually debugging the AoIs and slot markers relative to the train.

Generated Final Train

models/generated_train/model_with_sensors.sdf

This is the final train model used in the active sensor experiment.

⸻

Typical Rerun Workflow

If Only the World Changes

Usually rerun:
	•	world_spawn.launch.py
	•	train_spawn.launch.py

If the new world changes how you inspect or validate placement, also rerun the AoI and sensor stages.

If the Train Model or Train Spawn Pose Changes

Rerun:
	•	train_spawn.launch.py
	•	aoi_spawn.launch.py
	•	aoi_spawn_debug.launch.py
	•	sensor_spawn.launch.py

If the AoIs Change

Rerun:
	•	aoi_spawn.launch.py
	•	aoi_spawn_debug.launch.py
	•	sensor_spawn.launch.py

If Only the Sensor Assignment Changes

Usually rerun:
	•	sensor_spawn.launch.py

If Sensor Definitions Change

Rerun:
	•	sensor_spawn.launch.py

⸻

Inspecting the Output

Once the final train is running, you can inspect the experiment in several ways:
	•	directly in Gazebo
	•	in the Gazebo entity tree
	•	via ROS2 topics
	•	in Foxglove

Useful ROS2 commands include:

ros2 topic list
ros2 topic echo /camera_1/image
ros2 topic echo /lidar_1/points

The thesis implementation is designed so that sensor outputs are exposed through ROS2 bridging and can be inspected externally during runtime  ￼.

⸻

Troubleshooting

Train Model Not Found

Check whether the model exists here:

models/base_models/<train_model>/model.sdf

Then verify that simulation_config.yaml uses the exact same model name.

World File Not Found

Check whether the world exists here:

worlds/<world_name>.sdf

Then verify the configured world name.

Sensor Injection Fails

Make sure the base train SDF contains:

<!-- AUTO-GENERATED SENSOR LINKS -->
<!-- END AUTO-GENERATED SENSOR LINKS -->

No Gazebo GUI in VNC

Check whether DISPLAY=:1 is set. The helper script already exports this.

Sensors Appear in the Wrong Location

This usually means one of the following is incorrect:
	•	AoI world pose
	•	train spawn pose
	•	sensor_mount_link offset
	•	the debug transformation stage was not rerun

Slot Names Cannot Be Resolved

Check that the slot names in sensor_assignment.yaml exactly match the generated names in:

generated_sensor_positions_relative.yaml


⸻

Conceptual Summary

The framework works in two main layers.

The first is the design layer:
	•	choose the world
	•	choose the train
	•	define AoIs
	•	generate candidate slots in world space

The second is the execution layer:
	•	transform slots into train-relative poses
	•	assign sensors to slots
	•	generate the final train variant
	•	run and observe the experiment in Gazebo and ROS2

This staged design is one of the key ideas of the thesis, because it separates world definition, train geometry, placement generation, and sensor assignment into reusable and configurable layers rather than coupling them into one static model  ￼.

