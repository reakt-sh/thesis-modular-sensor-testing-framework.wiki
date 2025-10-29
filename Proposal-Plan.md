# Problem description: 
In the DataTrain project, we are developing an autonomous train, whose perception, control, and decision logic must be tested under realistic and reproducible virtual conditions.
To achieve this, we are creating a Software-in-the-Loop (SIL) environment that allows us to simulate real-world scenarios, including the physical characteristics of the train, the track, and the surrounding environment, within a 3D simulation framework.

The overarching goal is to evaluate both software and hardware behavior virtually, reducing the need for extensive and costly field testing while improving safety and reproducibility.

The focus of this Bachelor project is the implementation of a deployment and testing architecture that enables a model train to be equipped with different types and configurations of sensors, and to evaluate the impact of these sensor setups on obstacle detection under various conditions.

# Planned Solutions/Goals: Include Visualization, Implemntation, Further tasks
- Hard requirements that have to be fulfilled by the end of your thesis:
  - To design a modular and extensible architecture that supports plug-and-play sensor configurations for at least 2 sensors (e.g., camera, LiDAR, radar, ultrasonic).
  - To allow future researchers to extend the framework easily with new sensors, fusion algorithms, or control logic
  - To provide a reproducible evaluation pipeline, where sensor setups and scenarios can be systematically tested and compared.
  - This system should support testing across a wide range of environmental conditions (at least 2) (such as fog, rain, or lighting variations) to evaluate how well different sensors and fusion approaches perform in detecting and classifying obstacles on the railway.
  - Implement a 3D Simulation of a train an its behavior when meeting basic obsticals (deceleration, acceleration) 
- Soft requirements that can be solved if time permits:
  - Implement all sensors
  - Implement all types of weather
  - explore the physiscs of the train and its movement in more detail
  - Be able to test for a variety of obstacles that can be easily 
  - Implement Userfriendly UI that allows for interaction with the Simulation to implement different scenarios, without having to access yaml or code
  - implement an actuation sim (maybe PID controller) 

The outcome of this work will be a modular Software-in-the-Loop testing environment for the DataTrain project that allows:

Flexible configuration and deployment of virtual sensors on a train model.

Automated testing of multiple sensor layouts and environmental conditions.

Quantitative evaluation of sensor and fusion performance based on metrics such as detection rate, latency, false positives, and coverage.

A well-documented and reusable framework that supports future research and development within the DataTrain project and beyond.

# Technical Approach

To achieve these goals, the project will adopt a ROS 2-based architecture as the middleware for communication between simulated components.
ROS 2 (Robot Operating System) is the industry standard for robotic research and development, used in both academic and industrial applications.
It offers modularity, interoperability, and scalability—allowing components to communicate via standardized topics, services, and actions.

ROS 2 is also the foundation for many modern robotic frameworks, including autonomous vehicles, mobile robots, and industrial automation systems.
Using ROS 2 ensures that the developed system follows state-of-the-art robotics practices and remains compatible with future extensions or integrations into larger projects.

The system will be implemented primarily in Python, which provides flexibility for rapid prototyping, testing, and integration of custom analysis tools.

For the simulation environment, we will use Gazebo (formerly Ignition Gazebo), a widely adopted 3D physics simulator that integrates seamlessly with ROS 2.
Gazebo enables the simulation of realistic train dynamics, track layouts, and sensor models, including the ability to introduce noise, occlusion, and environmental effects.
This setup allows the evaluation of both the perception and control layers of the system in a fully virtual environment.

 #Impelmentations: think about Constrains, no crashes, 

# Expected Outcome, How to evaluate 

The outcome of this work will be a modular Software-in-the-Loop testing environment for the DataTrain project that allows:

- Flexible configuration and deployment of virtual sensors on a train model.

- Automated testing of multiple sensor layouts and environmental conditions.

- Quantitative evaluation of sensor and fusion performance based on metrics such as detection rate, latency, false positives, and coverage.

- A well-documented and reusable framework that supports future research and development within the DataTrain project and beyond.

# Schedule outlining your proceeding (this includes writing the thesis, see next section) What, when, Motivation

1. Proposal writing 