
This page describes the design philosophy and technical approach for creating a modular, configurable sensor system for our rail vehicle simulation.
The goal is to support fast prototyping, flexible sensor layouts, and simple configuration management, without requiring precise CAD geometry of the train.


## 1. Configuration UI

We created a Python script called configure_gazebo.py, built using Textual, to provide a lightweight UI for selecting:
	•	Which world to load
	•	Which train model to spawn

This is our first modular interface.
The script generates a simulation YAML file containing the chosen configuration.

The generated YAML file is consumed by our ROS 2 launch system, which:
	•	Loads the selected world
	•	Spawns the chosen train model
	•	Applies initial settings

This setup runs inside Docker, with a small helper script that executes the configuration UI and launches the simulation.


## 2. Motivation for Sensor Modularity

The project requires rapid experimentation with different sensor layouts:
* Cameras
* Lidars
* IMUs
* Track inspection sensors
* Future sensor types

These sensors may be mounted in different locations on the train.
The main goals are:
*  Flexibility: Easily add/remove sensors
*  Speed: Make changes by editing YAML, not SDF files
*  Simplicity: Use an abstracted geometric model in early development
*  Scalability: Allow the system to evolve into better positioning schemes later


## 3. Treating the Train as a Bounding Box

To avoid dealing with complex CAD geometry in early stages, we treat the train as a simple rectangular bounding box:

length (X)
width  (Y)
height (Z)

Gazebo already computes an axis-aligned bounding box for every model, so this abstraction works naturally.

The train is conceptually represented as:

A rectangular prism mounted on wheels.

This allows us to define predictable, stable regions where sensors can be attached.



## 4. Sensor Mounting Regions

We identify four primary regions on the train where sensors make sense:
* Front — forward-looking perception
* Top — overhead sensors (e.g., lidar dome, GPS)
* Bottom — track inspection sensors
* Sides — left and right (e.g., platform or clearance monitoring)
* If you are missing the back thats pretty much another front


Each region is represented by a virtual coordinate frame relative to the bounding box.
Sensors are placed relative to these frames, not absolute world coordinates.

This creates a stable, modular mounting system.


5. Future Subdivision of Regions

To support more granular placement later, we plan a system of recursive area subdivision:
* Main region: left
* Subregions: left_upper, left_lower
* Further subdivision: a “checkerboard” of possible mounting squares

This pattern gives:
* Symmetry
* Clean positioning
* Expandability without breaking existing configs

But for now, we keep the system simple and work with the four main regions.

## 6. Sensor Configuration via YAML

Sensors will be defined in a dedicated file:

config/sensors.yaml

Each sensor entry specifies:
* Type (camera, lidar, imu, etc.)
* Mount region (front, top, bottom, left, right)
* Offsets relative to the region frame (optional)
* Orientation in RPY
* Sensor-specific parameters

Example:

sensors:
  - name: front_lidar
    type: lidar
    region: front
    offset_xyz: [0.0, 0.0, 0.2]
    offset_rpy: [0, 0, 0]
    params:
      range: 30
      resolution: 1024

This provides intuitive, human-readable configuration without touching SDF manually.

## 7. Python Loader: Generating Sensor SDF Elements

A Python loader will:
* Read the sensors.yaml file
* Calculate the pose for each sensor based on:
**  The bounding-box region
** The offsets
* Generate necessary <link> and <sensor> elements
* Insert them into the train model’s SDF dynamically before spawning

This decouples sensor logic from the base train model.

## 8. Model Templates and Region Definitions

The train model will contain template frames for each main region:

front_mount_link  
top_mount_link  
left_mount_link  
right_mount_link  
bottom_mount_link  

The Python loader attaches sensors relative to these frames.

Later, subregions can be added easily by extending the template or defining them programmatically.


## 9. Running the Full Example

The final pipeline becomes:
1. User selects train + world via configure_gazebo.py
1. System loads sensors.yaml
1. Python loader injects sensors into the SDF
1. ROS launch spawns:the world, the train with sensors, the necessary bridges and topics

This creates a complete simulation setup with fully modular, YAML-driven sensors.
