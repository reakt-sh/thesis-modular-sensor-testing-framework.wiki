# Deployment
- Mac OS approach 
- Mac & Docker Approach  

# Tech Stack Overview:

- What is Gazebo: A physics simulator 
- What is ROS2: Middle Ware for Robotics:ROS (Robot Operating System) is an open source software development kit for robotics applications. ROS offers a standard software platform to developers across industries that will carry them from research and prototyping all the way through to deployment and production
- What is RViz2: Visualization tool that can run on ROS
- Plotters, Actuation sim ( not decided yet)

# Terminology: 
- Python Node In ROS 2, a node is just a program that does one job in your system. Think of each node as a micro-service that talks to others through topics or services.
- A GUI is any graphical window or interface where you can see or interact with the simulation or data. In Our Project we plan to use: 
--Gazebo GUI: Shows the 3D simulation world — the train, tracks, obstacles, sensors. You can play/pause physics,
--RViz2 GUI: Shows sensor data — LiDAR point clouds, camera images, tf frames, detection markers. Great for debugging.
-- Foxglove Studio / PlotJuggler/ other Plotters: Optional GUIs for analyzing recorded data (graphs, timelines).
- headless sim: Headless = no GUI windows, no rendering.
The simulation still runs physics and sensors, but it doesn’t draw anything on your screen.
-Actuation sim: “Actuation” = the part that moves the robot — motors, brakes, steering, etc.
In simulation, it means simulating how commands (like “apply brakes”) affect movement. (PID controller)
- ROS bag:(file extension .db3 in ROS 2)A ROS bag is basically a data recorder for your ROS 2 system.
It records everything that flows through your ROS topics — sensor streams, detections, decisions, etc.
Think of it as a black box flight recorder for your simulation or robot. Nedded for Data logging, Post-processing, Debugging and Vidualization